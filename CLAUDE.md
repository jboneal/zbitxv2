# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**sbitx** (also called zbitx) is a Software Defined Radio (SDR) transceiver application for amateur radio, designed to run on Raspberry Pi. It supports multi-mode operation (USB, LSB, CW, FT8/FT4, AM, NBFM, Fldigi digital modes) with a GTK3 GUI, web-based remote control, and hardware interfaces for the sBitx radio board.

## Build

```bash
make                 # Build the main application (preferred)
./build sbitx        # Alternative build script (requires explicit target)
```

Both approaches create `audio/`, `data/`, and `web/` directories, initialize the SQLite logbook if absent, then compile all `.c` files and link against wiringPi, ALSA, FFTW3, FFTW3f, pthreads, ncurses, sqlite3, and GTK3.

To rebuild the FT8 codec library (`ft8_lib/libft8.a`):

```bash
cd ft8_lib
make all     # Build encode/decode tools and test binary
make install # Build and install libft8.a
```

Run FT8 codec unit tests:

```bash
cd ft8_lib
make run_tests
```

## v2 Hardware Platform

The zBitx v2 splits responsibilities across two boards:

- **Main processor — Raspberry Pi Zero 2 W**: runs Linux and the `sbitx` C app from this repo. All SDR DSP (FFT, demod, mod), ALSA audio I/O, GTK touchscreen UI, hamlib, web server, FT8 decoder, and logbook live here.
- **Display controller — Raspberry Pi Pico (RP2040)**: drives the TFT, encoders, and buttons on the front panel. Source at `/Users/johnoneal/Documents/projects/zbitxv2-front-panel`. The files use the `.ino` extension because the build uses the arduino-pico core (Earle Philhower's RP2040 Arduino core), but the target is a Pico, **not** an Arduino board. Firmware ships as `zbitx_front_panel_v2.ino.uf2` and is flashed by booting the Pico as USB mass storage (power on with the tuning knob held).

In v1, the front panel communicated over I2C, causing audio chug and CW keying delays. In v2, the Pi Zero's WiFi runs simultaneously as an access point (SSID `zbitx`) and a regular WiFi client; the Pico connects to the Zero over WiFi.

## Architecture

### Signal processing pipeline

The core DSP uses **frequency-domain (overlap-save) convolution** via FFTW3, not traditional time-domain FIR filters. Audio samples come in from ALSA at 48 kHz, an FFT converts them to the frequency domain, bin rotation shifts the desired carrier to baseband, a frequency-domain filter window is applied, and an IFFT reconstructs the time-domain audio. This approach achieves steep filter skirts without ringing.

Key files:
- `sbitx_sound.c` — ALSA audio thread; calls `sound_process()` each block
- `fft_filter.c` — Frequency-domain filtering, overlap-save convolution
- `vfo.c` — Phase-accumulator VFO (tone generation)
- `sdr.h` — Core DSP structs (receivers, FFT state, filter parameters)

### Hardware abstraction

- `si5351v2.c` / `si570.c` — Frequency synthesizer drivers (I2C)
- `i2cbb.c` — Bit-banged I2C master over GPIO (used for synthesizers, OLED)
- `oled.c` — SSD1306 OLED display driver
- `sbitx_utils.c` — GPIO relay and band-switch control (wiringPi)

### Demodulation / modulation

- `modems.c` — Mode dispatch and FT8 QSO state machine
- `modem_ft8.c` — FT8/FT4 interface to `ft8_lib/libft8.a`
- `modem_cw.c` — CW (Morse) encoder/decoder
- `ft8_lib/` — Standalone FT8/FT4 codec (Kiss FFT, LDPC, pack/unpack)

### User interface

- `sbitx_gtk.c` — GTK3 window, drawing, encoder/button input
- `settings_ui.c` — Settings panel
- `hist_disp.c` — Spectrum histogram display
- `sdr_ui.h` — UI function declarations, version constant, font/color definitions
- `main_ui.ini` — Declarative UI field definitions (loaded at runtime)

The GUI is built around a single `struct field` control type (defined in `how_gui_is_organized.txt`). Every on-screen element — frequency, mode, gain, buttons — is a `field` with `x/y/width/height`, a `value_type` (`NUMBER`, `SELECTION`, `TEXT`, `TOGGLE`, `BUTTON`), and a `cmd` string. When the user interacts with a field, `do_cmd("cmd=value")` is called. Commands with a `#` prefix (e.g. `#wpm=12`) are intercepted in `do_cmd()` before being forwarded to `sdr_request()` in `sbitx.c`. All rendering uses only `draw_text()`, `fill_rect()`, and `rect()` — no native widget toolkit controls.

### Connectivity

- `webserver.c` + `mongoose.c` — Embedded HTTP/WebSocket server on port 8080 (port 80 via iptables redirect)
- `remote.c` — Telnet command server on port 8081
- `hamlib.c` — Hamlib CAT protocol compatibility
- `telnet.c` — DX Cluster/RBN telnet client

### Configuration & data

- `data/hw_settings.ini` — Hardware pin assignments, audio card index, frequency calibration
- `data/user_settings.ini` — Callsign, grid locator, power level
- `main_ui.ini` — UI layout / field definitions
- `data/sbitx.db` — SQLite3 QSO logbook (schema in `data/create_db.sql`)
- `data/sbitx_wisdom.wis` — FFTW3 wisdom cache (speeds up FFT plan initialization)
- `ini.c` — INI file parser used for all `.ini` config files

### Audio loopback (WSJT-X integration)

The `snd-aloop` kernel module creates three virtual ALSA cards:
- `hw:1,0`/`hw:1,1` — sbitx RX output → WSJT-X capture
- `hw:2,0`/`hw:2,1` — WSJT-X TX output → sbitx TX input

Enable at boot via `/etc/rc.local`:
```bash
sudo modprobe snd-aloop enable=1,1,1 index=1,2,3
```

## Coding Conventions

From `coding_convention.txt`:
- `snake_case` for all function and variable names
- Prefer `static` variables to limit scope to file/function; avoid globals
- Opening brace on the same line (K&R style) — keeps code compact for the 800×480 display
- New modules start as standalone C programs with their own `main()` for testing; comment out `main()` when integrating
- Debug output via `printf`, commented out before merging to production
- Favor simple readable code over clever/efficient code

## Runtime

```bash
./sbitx   # Launch the radio (requires hardware, ALSA loopback, and GPIO access)
```

The process starts the audio thread, GTK event loop, web server (port 8080), and telnet server (port 8081) concurrently.

## Dependencies

Install order matters — see `install.txt` for full steps:

1. wiringPi (from drogon.net deb)
2. FFTW3 double + single precision (build from source at fftw.org)
3. `sudo apt-get install ncurses-dev libasound2-dev libgtk-3-dev libgtk+-3-dev libsqlite3-dev ntp ntpstat`
4. `snd-aloop` kernel module (ALSA loopback)
5. AudioInjector WM8731 dtoverlay in `/boot/config.txt`
6. iptables redirect port 80 → 8080
