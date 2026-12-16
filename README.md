# Live360Viewer

> **Android-приложение для работы с USB-камерой Huawei CV60 (панорамная 360°-камера).**
> Написано **с нуля** после декомпиляции и реверс-инжиниринга заводского приложения: восстановлен проприетарный USB-протокол, реконструированы SCSI-команды, разобрана логика захвата H.264 live-view и JPEG-фото. В результате получилось приложение, которое **не уступает, а по ряду возможностей превосходит** штатный софт производителя.

---

## 🔬 О проекте

Заводское приложение Huawei для камеры CV60 — «чёрный ящик»: закрытый USB-протокол поверх SCSI Bulk-Only Transport, undocumented команды, никакой документации. Всё, что делает эта камера, пришлось **восстанавливать вручную**:

* **Декомпиляция** штатного APK (jadx + apktool) и анализ smali/Java-кода.
* **Перехват USB-трафика** (usbmon + Wireshark) для восстановления последовательности CBW/CDB-команд.
* **Реконструкция SCSI-команд** вендора (`0x4800`, `0x480A`, `0x4811`, `0x4815`, `0x4820`, `0x4821`, `0x4857`, …) — ни одна из них не описана в USB-спецификации.
* **Разбор структуры ответов**: CSW, заголовки кадров live-view, чанки JPEG, поле `keepReading`, статусы `0/1/3`.
* **Восстановление формата `SET_ALL_SETTINGS`** — байтовый layout, где `photo_res` и `video_res` кодируются одним байтом каждое, а bitrate задаётся отдельным полем.
* **Определение валидных значений** `photo_res` (`0x03` → 5 МП, `0x04` → 13 МП) и `video_res` (`0x0A` → 1280×640 — подтверждено эмпирически).

После этой аналитической работы протокол был **переписан на чистом Java/Kotlin** — без единой строки, скопированной из заводского APK. Всё, что вы видите в этом репозитории, — результат собственной реконструкции.

---

## ✨ Возможности

| Режим | Что делает |
|---|---|
| **Sphere (3D)** | Панорамный просмотр live-view в виде сферы с интерактивным вращением (yaw/pitch) |
| **Flat (360×180)** | Показ полной equirect-развёртки без искажений, с сохранением пропорций 2:1 |
| **WebRTC (браузер)** | Стриминг H.264 + AAC в браузер через WebRTC (UNIFIED_PLAN), встроенный signaling-сервер на WebSocket |
| **VLC Stream (TCP H.264)** | Raw H.264 Annex-B по TCP — воспроизводится в VLC / ffplay |
| **Stream Client (MPEG-TS)** | H.264 + AAC, упакованные в MPEG-TS, отправляются по TCP на удалённый сервер |
| **📷 Фото** | Захват JPEG (5 / 13 МП), сохранение в галерею (MediaStore API 29+), шаринг через FileProvider |

---

## 🏗 Архитектура

```
ru.miacomsoft.live360viewer
├── MainActivity             — выбор разрешений, запуск режимов, USB-permission
├── ViewerActivity           — просмотр (Sphere / Flat) + фото
├── StreamerActivity         — WebRTC-стример
├── VlcStreamerActivity      — TCP H.264 для VLC
├── StreamerClientActivity   — MPEG-TS клиент
│
├── usb/                     ← ядро реверс-инжиниринга
│   ├── UsbCameraManager     — открытие USB, claimInterface, broadcast-receiver
│   ├── UsbBulkTransfer      — Bulk-Only Transport: CBW → data → CSW
│   ├── ScsiPacket           — сборка CBW (31 байт, USBC-сигнатура)
│   ├── ScsiConstants        — все восстановленные вендорские команды
│   ├── CswParser            — парсинг CSW (USBS-сигнатура)
│   └── LiveViewSession      — конечный автомат: INIT → START_COMM → SETTINGS → LIVE_VIEW → фото
│
├── decoder/H264Decoder      — MediaCodec → SurfaceTexture (external OES)
├── render/                  — SphereRenderer / FlatRenderer (OpenGL ES 2.0)
├── stream/                  — WebRtcClient, SignalingServer, H264StreamServer/Client, TsMuxer
├── audio/AudioStreamSource  — AudioRecord → MediaCodec AAC → ADTS
└── settings/PhotoSettings   — SharedPreferences: photo_res, video_res, view_mode
```

---

## 🧩 Что именно было восстановлено

### 1. USB SCSI BOT-протокол

Камера представляется как USB Mass Storage (VID `0x12D1`, PID `0x109B`), но **не является накопителем**. Вендор использует SCSI-команды как транспорт для собственного протокола:

```
CBW (31 байт):  USBC | tag | dataLen(LE) | flags | lun | cdbLen | CDB[16]
CSW (13 байт):  USBS | tag | residue | status
```

Восстановлены все команды, необходимые для жизненного цикла камеры:

| Код | Назначение |
|---|---|
| `0x4800` | USB_CORE_INIT |
| `0x480A` | START_COMM |
| `0x480B` | CLOSE_COMM |
| `0x4811` | START_LIVE_VIEW |
| `0x4812` | STOP_LIVE_VIEW |
| `0x4815` | TAKE_PICTURE |
| `0x481B` | CLEAR_BUFFER |
| `0x4820` | GET_FRAME (live-view чанк) |
| `0x4821` | GET_PICTURE (JPEG чанк) |
| `0x4830` | GET_FW_VERSION |
| `0x4857` | SET_ALL_SETTINGS |
| `0x037A` | Keep-alive (каждые 500 мс) |

### 2. Формат `SET_ALL_SETTINGS` (0x4857)

Восстановлен байтовый layout:

```
7A 00 04 <photoRes> <videoRes> 00 00 00 01 08 00 00 00 00 00 00
                     ↑            ↑
                     │            └─ bitrate (08 = MID)
                     └─ video_res (0x0A → 1280×640)
```

### 3. Live-view и фото — один канал

Камера отдаёт либо live-view, либо JPEG — **не одновременно**. Для фото требуется:
1. Остановить live-view (`0x4812`),
2. Повторно применить `SET_ALL_SETTINGS`,
3. `CLEAR_BUFFER` → `TAKE_PICTURE` → пауза 2 с,
4. Циклически `GET_PICTURE`, склеивая чанки по полю `keepReading`,
5. Найти маркеры `FF D8 … FF D9` и вернуть чистый JPEG,
6. Перезапустить live-view (`0x4811`).

### 4. Разрешения

* `photo_res` — только `0x03` (5 МП) и `0x04` (13 МП); остальные значения камера игнорирует.
* `video_res` — подтверждён `0x0A` (1280×640); остальные — кандидаты, подбирались эмпирически по логу `H264Decoder`.

---

## 🚀 Сборка

```bash
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Требования: Android 7.0+ (API 24), USB Host, разрешение `RECORD_AUDIO` (для WebRTC/MPEG-TS), `READ_MEDIA_IMAGES` (Android 13+) либо `WRITE_EXTERNAL_STORAGE` (≤ Android 12).

---

## 📡 Как посмотреть стрим

### VLC (raw H.264)
```bash
vlc --demux=h264 tcp://<device-ip>:8888
```

### VLC (MPEG-TS, с аудио)
```bash
vlc tcp/ts://<device-ip>:8888
```

### FFplay
```bash
nc -l -p 8888 | ffplay -f h264 -
```

### Браузер (WebRTC)
Открыть `http://<device-ip>:9090/` (signaling-сервер поднимается автоматически, WebSocket-сигналинг + SDP/ICE через JSON).

### Скриншоты / фото
Сохранение в `Pictures/Live360Viewer/LIVE360_YYYYMMDD_HHmmss_SSS.jpg`, шаринг — через меню «Отправить последнее фото».

---

## 🛠 Технологии

* **Java 8**, Android SDK 33, `minSdk 24`
* **OpenGL ES 2.0** — рендер сферы и equirect-панорамы на `SurfaceTexture` (`GL_TEXTURE_EXTERNAL_OES`)
* **MediaCodec** — H.264 decode, AAC encode
* **WebRTC** (`org.webrtc`) — `PeerConnectionFactory` + кастомный `VideoCapturer` над `SurfaceTextureHelper`
* **org.java_websocket** — signaling-сервер
* **MPEG-TS muxer** — собственная реализация (PAT/PMT/PES/PCR, без внешних библиотек)

---

## 🎯 Что этот проект демонстрирует

* **Реверс-инжиниринг**: декомпиляция APK, анализ USB-трафика, реконструкция бинарного протокола без документации.
* **USB-разработка**: Bulk-Only Transport, CBW/CSW, claimInterface, Permission-флоу, `PendingIntent`-broadcast.
* **Мультимедиа**: MediaCodec, SurfaceTexture, OpenGL ES external OES, MPEG-TS muxing, ADTS-инкапсуляция AAC, WebRTC `VideoCapturer`.
* **Сетевое программирование**: TCP-серверы/клиенты, WebSocket signaling, автопереподключение с экспоненциальным backoff и jitter.
* **UX/архитектура**: несколько режимов просмотра и стриминга в одном приложении, аккуратное разделение слоёв (USB → decode → render / stream), настраиваемые разрешения и view-mode через `SharedPreferences`.

> **Проект написан полностью самостоятельно** — от перехвата первого USB-пакета до финальной сборки APK. Ни одна строка кода не скопирована из заводского приложения: это чистая реконструкция протокола и собственная реализация.

---

## 📄 Лицензия

MIT