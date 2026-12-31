# From ESP32-S3 Firmware Flashing to ListenAI Arcs Mini 3 Unboxing & ADB Deep-Dive: XiaoLing AI Edge-Cloud Review

[中文](README.md) | **English**

I recently participated in ListenAI's "XiaoLing AI" ESP32 firmware hands-on program. From an embedded developer's perspective, this repository documents the full end-to-end experience: **ESP32-S3 flashing & provisioning → Arcs Mini 3 hardware unboxing → low-level system benchmarks via ADB / UAC1 debug interfaces → objective side-by-side comparison**.

---

## 1. First Stop: Flashing `xiaoling-esp32` on a Generic ESP32-S3 Board

Before testing the Arcs Mini 3, I tried the `xiaoling-esp32` firmware on a generic **ESP32-S3 (N16R8: 16 MB Flash + 8 MB Octal PSRAM)** breadboard core board.

### 1.1 Firmware Selection & Flashing

`xiaoling-esp32` is adapted and extended from the open-source `xiaozhi-esp32` project. Its Release page (tested with **`v2.2.1`**) provides **126 prebuilt merged images** (`merged-binary.bin`) for mainstream boards, so you can get started immediately without setting up a local ESP-IDF 6.1 build environment.

Since my test board is a bare N16R8 core board without an onboard I²C audio codec, I picked the most compatible build — **`xiaoling_bread-compact-wifi-128x64_v2.2.1.zip`** — and flashed it directly to address `0x0` with `esptool`:

```powershell
esptool --chip esp32s3 --port COM8 --baud 460800 write-flash 0x0 merged-binary.bin
```

Measured flashing stats:
- Merged binary size: `15,101,952` bytes (~14.4 MB; compressed transfer 4.93 MB)
- Flash duration: ~138 seconds at 460800 baud, verified via hash check on the first try.

### 1.2 Engineering Details & Provisioning

Inspecting the `bread-compact-wifi` board configuration and source code revealed a few thoughtful details:
- **Graceful display fallback**: Even when no SSD1306 OLED is wired to the default pins (`GPIO41 / GPIO42`), a failed `esp_lcd_panel_init` falls back cleanly to `NoDisplay()` instead of triggering an `ESP_ERROR_CHECK` panic, allowing a bare board to boot and provision normally.
- **BLE BluFi provisioning**: On ESP32-S3, BLE BluFi is enabled by default and advertises as `Xiaoling-XXXX` (last 4 hex digits of the MAC address). In the **XiaoLing AI (小聆AI)** WeChat Mini Program, choose *Add Device → ESP32 → Bluetooth Provisioning*, enter 2.4 GHz Wi-Fi credentials, and bind the device.
- **Console port note**: `CONFIG_ESP_CONSOLE_USB_SERIAL_JTAG=y` is enabled by default, so runtime logs go to the ESP32-S3's native USB port rather than external UART0 (which only outputs the ROM bootloader lines).

**Takeaway**: Flashing `xiaoling-esp32` onto an existing ESP32-S3 board has a very low barrier to entry, but a bare devboard lacks an enclosure, microphone, amplifier/speaker, and camera — building a complete desktop AI companion on a breadboard still takes extra wiring and parts.

---

## 2. Arcs Mini 3 Unboxing & Hardware Overview

After the ESP32 firmware trial, I received the **ListenAI Arcs Mini 3** development kit. Compared to a bare core board, Arcs Mini 3 ships as a compact, all-in-one desktop AI terminal.

### 2.1 Front Face & Button Controls

Housed in a clean white enclosure, the front integrates a square color display, a microphone pinhole (top-left), and a front-facing camera (top-center) for multimodal visual recognition.

![Arcs Mini 3 Front View](images/02_front.jpg)

The included quick-reference sheet maps almost all interactions to a single **Function** button:
- **Long-press (>3 s)**: Power ON / OFF
- **Single-click**: Button-triggered voice wake-up
- **Double-click**: Open camera photo preview
- **Triple-click**: Display Mini Program QR code for quick binding
- **5× rapid clicks**: Clear Wi-Fi credentials and re-enter provisioning mode
- **8× rapid clicks**: Factory reset
- **Function + RST (while plugging in USB)**: Enter Recovery flashing mode

![Button Operation Guide](images/01_manual.jpg)

### 2.2 Side Ports & Rear Speaker

- **Right side** (top to bottom): Function button, RST button, expansion header, and USB Type-C port (power + debugging).

![Right Side Buttons, Expansion Header & Type-C](images/03_side_typec.jpg)

- **Left side**: MicroSD / TF card slot for local storage and audio playback.

![Left Side TF Card Slot](images/05_side_tf.jpg)

- **Rear**: Clean 5×7 perforated speaker grille.

![Rear Speaker Grille](images/04_back_speaker.jpg)

---

## 3. Connected to PC: ADB & UAC1 Low-Level Benchmarks

Powering on Arcs Mini 3 and plugging its Type-C port into Windows revealed a nice developer-friendly surprise: **instead of a plain USB-UART bridge, it uses CherryUSB to enumerate two standard USB interfaces simultaneously**:

1. **`ADB Interface`** (`USB\VID_0483&PID_0ADB&MI_00`) — direct `adb shell` access to the onboard RTOS debug shell;
2. **`CherryUSB UAC1 Audio`** (`USB\VID_0483&PID_0ADB&MI_01`) — recognized driver-free on Windows as a standard USB microphone (`2- CherryUSB UAC1 Audio`), which pairs with the shell command `wakeup_uac_record` for capturing wake-word audio streams.

Below are live telemetry measurements collected directly via `adb`.

### 3.1 Firmware Version & Heap Usage

Queried via `adb devices -l`, `adb shell version`, and `adb shell heap`:
- **Device ID**: `product:arcs_mini3`, `model:arcs_mini3`
- **Firmware Version**: `3.3.1-0b721d40`
- **Heap Pools**:

```text
   [Start]      [End]   [Alloc/BK]    [Free/BK]   [Total/BK] [MaxFree/BK]    [Alloc/B]     [Free/B]  [MinFree/B]
0x2830ad20 0x2840ad20          196            6          202       622592       418788       627100       612544
0x28442de0 0x287b2de0         1155           42         1197      1474560      1983480      1614212      1251760
0x20036d94 0x2003b594           14            1           15        16384          232        17408        17372
```

Even with LVGL UI, Wi-Fi stack, WebSocket, local wake-word detection, and the Lua miniapp runtime all running concurrently, the two main memory pools still have **~2.2 MB free** (612 KB + 1.54 MB), with historical minimum free memory staying above 1.8 MB.

### 3.2 RTOS Thread Scheduling & CPU Load

Output from `adb shell threads`:

| Thread | Subsystem | Stack (B) | Peak Stack Used | CPU % |
| :--- | :--- | :---: | :---: | :---: |
| `IDLE` | Idle task | 2048 | 16.2% | **56%** |
| `png.decode` | PNG animation/image decoder | 16384 | 14.9% | 11% |
| `worq.ui` | LVGL UI render worker | 16384 | 20.2% | 9% |
| `ws_send` | Cloud WebSocket uplink | 12288 | 25.1% | 2% |
| `audio_send` | Audio capture & upload | 8196 | 48.9% | 1% |
| `wakeup_out_task` | Local wake-word output | 16388 | 15.4% | 1% |
| `miniapp.lua` | Lua miniapp engine | 32768 | 1.9% | <1% |
| `pcm_play` / `usb_audio` | Audio playback / UAC1 | 2048 / 4100 | 51.2% / 8.1% | <1% |

With **56% IDLE headroom** during standby, the SoC handles UI animation decoding and audio pipelines comfortably without stack pressure.

### 3.3 Wi-Fi RF & Hardware AEC Audio Chain

- **Wi-Fi scan**: `adb shell wifi scan` detected **19** 2.4 GHz access points indoors, maintaining a stable `-51 dBm` RSSI on the connected test AP.
- **Audio gain & hardware AEC**: `adb shell gain print` exposes independent analog/digital gains for MIC, AEC reference, and Speaker:

```text
Current Gain Settings:
      MIC: analog=36 dB, digital=0 dB
      AEC: analog=26 dB, digital=0 dB
  Speaker: analog=0 dB, digital=-18 dB
```

Background logs also confirm the local wake-word algorithm (`wakeup_algo`) runs continuously. Having a dedicated hardware AEC reference path is a major reason barge-in / interrupt wake-up feels much more reliable than on typical breadboard DIY setups.

### 3.4 Lossless LVGL Screencaps: Multi-Turn Voice & Multimodal Vision Tests

The onboard ADB shell includes a `screencap` command (`adb exec-out screencap`) that dumps the raw LVGL framebuffer directly as a lossless PNG. Below is the complete end-to-end capture sequence:

#### (1) Standby & Voice Listening
- **Standby screen**: Displays Wi-Fi, cloud sync, device name `Arcs-Mini3`, charging indicator, a 3D animated avatar, and rotating wake-word prompts.

![Standby Lossless Screencap](images/06_screen_idle.png)

- **Listening state**: Triggered via button press or `adb shell interact start`, pushing `[0] VOICE_SESSION` onto the intent stack and switching immediately to the "Listening / Please speak" waveform UI.

![Listening Lossless Screencap](images/07_screen_listening.png)

#### (2) Multi-Turn Voice Dialogue & Streaming Subtitles
During live multi-turn voice conversations, the header switches to "Speaking" (`说话中`), the avatar animates with red audio bars, and streaming subtitles render in sync with TTS playback:

![Voice Dialogue Turn 1](images/08_screen_speaking_1.png)

Follow-up turns retain context naturally without needing to repeat the wake word:

![Voice Dialogue Multi-Turn Continuation](images/09_screen_speaking_2.png)

#### (3) Camera Preview & Multimodal Visual Recognition
**Double-clicking the Function button** opens the live front-camera preview ("Single-click: Capture & Recognize / Long-press: Exit"). For a real-world hardware test, I held an **embedded PCB with green terminal blocks and LED indicators** in front of the lens:

![Live Camera Preview](images/10_screen_camera_preview.png)

Clicking the button snaps the photo and enters the upload state ("Recognizing / Uploading photo..."):

![Uploading Photo for Multimodal Recognition](images/11_screen_vision_uploading.png)

After **~4 seconds**, the cloud multimodal model began streaming its spoken response while keeping the captured frame on screen with scrolling subtitles:

![Multimodal Recognition Result 1](images/12_screen_vision_result_1.png)

![Multimodal Recognition Result 2](images/13_screen_vision_result_2.png)

It accurately identified: *"It is a circuit board with electronic components, several small indicator lights, metal mounting brackets, held in a hand, with bright light beside it"* — even correctly noting the harsh backlit ceiling lamp in the background, with ~4 s end-to-end latency.

I also tested `sd scan` with no TF card inserted; it cleanly reported hardware probe failure without hanging.

---

## 4. Side-by-Side Comparison

| Dimension | Generic ESP32-S3 + `xiaoling-esp32` | ListenAI Arcs Mini 3 |
| :--- | :--- | :--- |
| **Getting Started** | Requires matching board config, wiring, and flashing | Pre-flashed out of the box; power on & scan QR |
| **Hardware Integration** | Bare board; external mic, amp, display, and enclosure needed | All-in-one enclosure with color LCD, camera, mic, speaker, TF slot |
| **Audio & Multimodal** | Depends on external modules; hard to tune AEC on a breadboard | Built-in hardware AEC reference loop + front camera vision |
| **Developer Debugging** | ESP-IDF + UART/USB-JTAG logs, huge community ecosystem | Dual CherryUSB (ADB + UAC1), built-in `screencap`, heap/thread/gain CLI |
| **Best Fit** | Low-cost experimentation with existing ESP32 boards & custom DIY wiring | Rapid edge-cloud voice/multimodal prototyping, Lua miniapps, zero-wiring evaluation |
