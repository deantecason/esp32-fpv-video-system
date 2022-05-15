## hx-esp32-cam-fpv

Low-latency Wi‑Fi FPV system based on ESP32 air units and a Linux/Raspberry Pi ground station.

The project provides:

- **Air unit firmware** for several ESP32 camera boards (ESP32‑CAM, XIAO ESP32S3 Sense, ESP32‑C5 proof‑of‑concept).
- **Ground station (GS)** application written in C++/SDL2 with OpenGL ES for low-latency video decoding, OSD and configuration.
- **Shared components** for MJPEG encoding/decoding, FEC, packetization, profiling and utilities.

---

### Key features

- **Low-latency FPV video** over Wi‑Fi using MJPEG and custom packetization.
- **Forward error correction (FEC)** and packet filtering to increase link robustness.
- **On-screen display (OSD)** with flight and link statistics, including frame loss, bandwidth and Wi‑Fi queue usage.
- **Built‑in development UI** for tuning quality, profiling and statistics (debug menu in GS).
- **VCD-based profiling** of the air unit with export to `hxVCDViewer` or other VCD viewers.
- **Multiple air-unit targets**:
  - `air_firmware_esp32cam` – classic ESP32‑CAM boards.
  - `air_firmware_esp32s3sense` – XIAO ESP32S3 Sense (OV2640).
  - `air_firmware_esp32s3sense_ov5640` – XIAO ESP32S3 Sense with OV5640.
  - `air_firmware_esp32c5` – ESP32‑C5 proof‑of‑concept (see `doc/esp32c5_air_unit.md`).

---

### Repository layout

- **Air firmware**
  - `air_firmware_esp32cam/` – ESP32‑CAM air unit (PlatformIO project).
  - `air_firmware_esp32s3sense/` – XIAO ESP32S3 Sense air unit (PlatformIO project).
  - `air_firmware_esp32s3sense_ov5640/` – XIAO ESP32S3 Sense + OV5640 (PlatformIO project).
  - `air_firmware_esp32c5/` – ESP32‑C5 proof‑of‑concept air unit (PlatformIO project).
- **Ground station**
  - `gs/` – C++/SDL2/OpenGL ES ground station application, built with `make`.
- **Shared components**
  - `components/air/` – air‑unit specific logic (Wi‑Fi, HTTP file server, queues, OSD integration, NVS config).
  - `components/common/` – shared FEC, packetization, AVI tools, CRC, JPEG parsing, MAVLink parser, utilities, profiler.
  - `components/esp32-camera/` – camera driver and sensor support (ESP32‑compatible camera component).
  - `components2/esp_tinyusb/` – TinyUSB component (USB disk and related support for some targets).
- **Documentation and tools**
  - `doc/` – hardware notes and development docs (for example `development.md`, `esp32c5_air_unit.md`).
  - `tools/` – helper tools (JPEG/VCD utilities, calculators).
  - `scripts/` – helper scripts for SD card and image preparation.

---

### Supported hardware

- **Air units**
  - ESP32‑CAM development boards (`BOARD_ESP32CAM`).
  - Seeed XIAO ESP32S3 Sense (`BOARD_XIAOS3SENSE`, with OV2640 or OV5640 depending on build flags).
  - ESP32‑C5 development/prototype hardware (`BOARD_ESP32C5`) – proof-of-concept; requires custom wiring and PCB work. See `doc/esp32c5_air_unit.md`.

- **Ground station**
  - Linux SBCs with OpenGL ES2 and SDL2; optimized/tested on **Radxa Zero 3W** and **Raspberry Pi 4**.
  - Desktop Linux with suitable GPU and drivers, as long as SDL2 + OpenGL ES2 and the required libraries are available.

---

### Prerequisites

- **Air firmware (ESP32)**
  - [PlatformIO CLI](https://docs.platformio.org/) or PlatformIO IDE.
  - Python 3.11 or earlier is recommended for some Espressif platforms (see comments in the `platformio.ini` files).
  - USB‑to‑UART adapter or native USB depending on the board.

- **Ground station**
  - GCC/G++ toolchain.
  - SDL2 development headers.
  - OpenGL ES 2.0 libraries.
  - TurboJPEG.
  - libpcap.
  - FreeType.

On Debian/Ubuntu/Raspberry Pi OS, a typical package set is:

```bash
sudo apt update
sudo apt install build-essential libsdl2-dev libturbojpeg0-dev \
    libpcap-dev libfreetype6-dev libgles2-mesa-dev
```

---

### Building the air unit firmware

Each air-unit is a separate PlatformIO project. The typical workflow:

1. Select the matching project directory:
   - ESP32‑CAM: `air_firmware_esp32cam/`
   - XIAO ESP32S3 Sense (OV2640): `air_firmware_esp32s3sense/`
   - XIAO ESP32S3 Sense (OV5640): `air_firmware_esp32s3sense_ov5640/`
   - ESP32‑C5 prototype: `air_firmware_esp32c5/`
2. Connect the board via USB/UART and determine the serial port.
3. Build and flash with PlatformIO:

```bash
cd air_firmware_esp32cam      # or the target of your choice
pio run -t upload             # use --upload-port if needed
```

Notes:

- All `platformio.ini` files configure `lib_extra_dirs` to use shared code from `components/`.
- Some environments use additional build flags such as `SENSOR_OV5640`, `USB_DISK_SUPPORT` or `USE_MOCK_CAMERA` to switch camera or USB functionality.
- OTA upload hooks are present but commented in the configuration; see `platformio.ini` if you want to experiment with OTA (`platformio_upload.py` and `/ota` endpoint on the air unit).

---

### Building the ground station (GS)

The ground station is built with a standard GNU Makefile:

```bash
cd gs
make          # or: make debug
```

By default the `Makefile`:

- Uses C++17 and `sdl2-config --cflags` for SDL2 integration.
- Links against `SDL2`, `GLESv2`, `turbojpeg`, `pcap`, `freetype`, `pthread`, `z`, `rt` and the standard C++ library.
- Targets OpenGL ES2 (`-DIMGUI_IMPL_OPENGL_ES2`).

The resulting `gs` binary can be run directly on the target Linux/Raspberry Pi device. See `doc/development.md` for Raspberry Pi development image details and KMSDRM notes.

---

### Runtime overview

- **Video path**
  - The air unit captures frames from the camera via the ESP32 camera component.
  - Frames are JPEG-compressed and split into packets with FEC applied (`components/common/fec.*`, `components/common/packets.*`).
  - Packets are transmitted over Wi‑Fi; the ground station receives them via `libpcap` and reconstructs frames.
  - The GS decodes JPEG using TurboJPEG and renders via OpenGL ES + ImGui (`gs/src/Video_Decoder.cpp`, `gs/src/osd*.cpp`).

- **OSD & development UI**
  - In the ground station, pressing **`d`** or **middle mouse button** opens the development/debug UI (see `doc/development.md`).
  - From the debug UI you can enable statistics graphs, start/stop profiling, and inspect link performance in real time.

- **Profiling**
  - The air unit can write timing data to VCD files on the SD card using the profiler in `components/common/vcd_profiler.*`.
  - VCD traces can be analyzed with `hxVCDViewer` or any other VCD viewer.
  - Profiling is controlled from the development UI (500 ms or 3 s capture windows).

---

### Configuration and customization

Places to start when configuring or extending the system:

- **Air unit**
  - `components/air/nvs_args.*` – non‑volatile settings and boot‑time arguments handling.
  - `components/air/wifi.*` – Wi‑Fi mode, channels and link configuration.
  - `components/air/osd.*` – information exposed to the OSD and telemetry overlay.
  - `components/air/index.html` – embedded HTTP UI served by the air unit firmware.

- **Common/link layer**
  - `components/common/fec.*`, `components/common/fec_codec.*` – FEC configuration.
  - `components/common/packets.*`, `components/common/packet_filter.*` – packetization, filtering and statistics.
  - `components/common/hx_mavlink_parser.*` – MAVLink parsing support.

- **Ground station**
  - `gs/src/osd_menu.*` – OSD menu entries and behaviour.
  - `gs/src/Comms.*`, `gs/src/socket.*` – link and socket handling.
  - `gs/src/utils/*` – helper utilities, radiotap parsing, configuration readers and misc tools.

When changing protocol‑level structures shared between air and ground, update both `components/common/*` and the GS sources that depend on them.

---

### Development notes

- `doc/development.md` describes the development UI, statistics graphs and profiling workflow.
- `doc/esp32c5_air_unit.md` documents current ESP32‑C5 proof‑of‑concept hardware options and constraints.
- Additional Raspberry Pi/ground-station image docs are available under `doc/`.

---

### License

This project is licensed under the **MIT License**. See `LICENSE` for full text.

