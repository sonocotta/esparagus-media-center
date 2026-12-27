# ESPHome Firmware Configurations

This directory contains ESPHome firmware configurations for all Esparagus Media Center devices. Each device has multiple configuration variants optimized for different use cases.

## Table of Contents

- [ESPHome Firmware Configurations](#esphome-firmware-configurations)
  - [Table of Contents](#table-of-contents)
  - [Overview](#overview)
  - [Hardware Variants](#hardware-variants)
    - [1. HiFi-Esparagus](#1-hifi-esparagus)
    - [2. Loud-Esparagus](#2-loud-esparagus)
    - [3. Louder-Esparagus](#3-louder-esparagus)
    - [4. Amped-Esparagus](#4-amped-esparagus)
    - [5. Esparagus Audio Brick](#5-esparagus-audio-brick)
      - [Audio Brick (ESP32)](#audio-brick-esp32)
      - [Audio Brick S3 (ESP32-S3)](#audio-brick-s3-esp32-s3)
      - [Audio Brick TAS58XX driver](#audio-brick-tas58xx-driver)
    - [8. HiFi-Esparagus-S3](#8-hifi-esparagus-s3)
    - [9. Esparagus Audio Brick Dual S3](#9-esparagus-audio-brick-dual-s3)
    - [11. Amped-Esparagus-Plus-S3](#11-amped-esparagus-plus-s3)
    - [12. Louder-Esparagus-Plus-S3](#12-louder-esparagus-plus-s3)
    - [13. Amped-Esparagus (rev M)](#13-amped-esparagus-rev-m)
    - [14. Esparagus Audio Brick TAS5828M (prototype)](#14-esparagus-audio-brick-tas5828m-prototype)
  - [Configuration Variants](#configuration-variants)
    - [Standard Media Player](#standard-media-player)
    - [Snapclient](#snapclient)
    - [Sendspin](#sendspin)
      - [Sendspin Duplex: Player and Mic Source on One Board](#sendspin-duplex-player-and-mic-source-on-one-board)
    - [Voice Assistant](#voice-assistant)
  - [Quick Start](#quick-start)
  - [Building and Flashing](#building-and-flashing)
    - [Using VS Code Tasks (Fast, as long as you have good hardware)](#using-vs-code-tasks-fast-as-long-as-you-have-good-hardware)
    - [Using Docker CLI](#using-docker-cli)
    - [Initial Flash via Serial](#initial-flash-via-serial)
    - [GitHub Actions CI/CD](#github-actions-cicd)
  - [Configuration](#configuration)
    - [Customizing Device Name](#customizing-device-name)
    - [Customizing Pinout](#customizing-pinout)
    - [Choosing the TAS58xx EQ Layout](#choosing-the-tas58xx-eq-layout)
    - [Optional Hardware Feature Toggles](#optional-hardware-feature-toggles)
    - [Advanced Configuration](#advanced-configuration)
  - [Secrets Management](#secrets-management)
    - [Setup Secrets File](#setup-secrets-file)
  - [Package System](#package-system)
    - [Core Packages (all devices)](#core-packages-all-devices)
    - [DAC-Specific Packages](#dac-specific-packages)
    - [Feature Packages](#feature-packages)
    - [Using Packages](#using-packages)
  - [Additional Resources](#additional-resources)
  - [Contributing](#contributing)
  - [License](#license)

---

## Overview

All configurations use:
- **ESP-IDF framework** for better audio performance and stability. I used to provide Arduino-based examples as well, but they proved to be a poor user experience.
- **Modular package system** for code reusability (see `packages/` directory)
- **Shared secrets** for Wi-Fi credentials and API keys
- **Common features**: Wi-Fi, OTA updates, API, debug logging, RGB LED, IR receiver

Each hardware variant has 2-3 firmware options depending on your use case.

---

## Hardware Variants

### 1. HiFi-Esparagus

**DAC**: PCM5100 (I2S)  
**Target**: High-quality line-level audio output, 2.1V RMS
**Features**: RGB LED, IR receiver

**Configurations:**
- `hifi-esparagus-idf.yaml` - Standard media player with mixer/resampler
- `hifi-esparagus-idf-snapclient.yaml` - Snapcast client, 2 variations - basic once and with software DSP controls
- `hifi-esparagus-idf-sendspin.yaml` - Sendspin synchronized playback, very much experimental but working quite impressively well

<img width="923" height="1224" alt="image" src="https://github.com/user-attachments/assets/add2bcec-46a6-4068-b173-084b964fcf83" />

---

### 2. Loud-Esparagus

**DAC**: Dual MAX98357A (I2S)  
**Target**: Built-in stereo amplifier for direct speaker connection (small speakers ~5W) 
**Features**: RGB LED, IR receiver, DAC enable control

**Configurations:**
- `loud-esparagus-idf.yaml` - Standard media player with mixer/resampler
- `loud-esparagus-idf-snapclient.yaml` - Snapcast client, 2 variations - basic once and with software DSP controls
- `loud-esparagus-idf-sendspin.yaml` - Sendspin synchronized playback, very much experimental but working quire impressively well

<img width="923" height="1224" alt="image" src="https://github.com/user-attachments/assets/a6aea826-c532-450e-8944-e5b7e8b16f27" />

---

### 3. Louder-Esparagus

**DAC**: TAS5805M (I2C + I2S) with built-in DSP  
**Target**: High-power output with advanced audio processing  
**Features**: RGB LED, IR receiver, optional OLED display, optional Ethernet (W5500)

**Configurations:**
- `louder-esparagus-idf.yaml` - Standard media player with TAS5805M DSP
- `louder-esparagus-idf-snapclient.yaml` - Snapcast client with DSP controls, software DSP makes less sense, since hardware DSP is much more efficient here
- `louder-esparagus-idf-sendspin.yaml` - Sendspin synchronized playback, very much experimental but working quire impressively well, especially in combination with built-in DSP

<img width="923" height="1224" alt="image" src="https://github.com/user-attachments/assets/36084c57-3cf2-4ce3-bc2d-26e8d5b52b04" />

---

### 4. Amped-Esparagus

**DAC**: PCM5100 (I2S) + TPA3110/TPA3128 amplifier  
**Target**: High-quality audio with powerful amplification  
**Features**: RGB LED, IR receiver, rotary encoder, optional Ethernet (W5500), optional OLED display

**Configurations:**
- `amped-esparagus-idf.yaml` - Standard media player with amplifier
- `amped-esparagus-j-idf.yaml` - Variant with Ethernet and OLED (Revision J/TPA3128 with MUTE amp control)
- `amped-esparagus-idf-snapclient.yaml` - Snapcast client, 2 variations - basic once and with software DSP controls
- `amped-esparagus-idf-j-snapclient.yaml` - Snapcast client (Revision J/TPA3128 with MUTE amp control)
- `amped-esparagus-idf-sendspin.yaml` - Sendspin synchronized playback
- `amped-esparagus-idf-j-sendspin.yaml` - Sendspin with Ethernet/OLED (Revision J/TPA3128 with MUTE amp control)

Revision M (TPA3118) moved to its own directory — see [13. Amped-Esparagus (rev M)](#13-amped-esparagus-rev-m) below.

<img width="923" height="1224" alt="image" src="https://github.com/user-attachments/assets/2b68df50-4e4d-4217-b161-adc9de40eb6e" />

---

### 5. Esparagus Audio Brick

Two hardware versions available:

#### Audio Brick (ESP32)

**DAC**: TAS5825M (I2C + I2S) with built-in DSP  
**MCU**: ESP32  
**Target**: Compact high-quality audio module  
**Features**: RGB LED, Ethernet

**Configurations:**
- `audio-brick-idf.yaml` - Standard IDF media player
- `audio-brick-snapclient.yaml` - Snapcast client
- `audio-brick-idf-sendspin.yaml` - Sendspin synchronized playback

All three configs bring up Ethernet (W5500) and Wi-Fi together, with Ethernet preferred
via `network: priority:` and automatic failover to Wi-Fi when the cable is unplugged.
This needs ESPHome 2026.8.1 or newer, and the OLED packages must stay excluded because
the W5500 shares the board's SPI pins with the display.

All examples allow 3 DSP configurations:

- 15-band EQ in ganged mode (both channels share DSP settings)
- 15-band Bi-amp (individual EQ per channel)
- Filter presets - allow applying 4th-order low or high frequency filters (60-150 Hz), mainly for bi-amp subwoofer/satellite use

#### Audio Brick S3 (ESP32-S3)

**DAC**: TAS5825M (I2C + I2S) with built-in DSP  
**MCU**: ESP32-S3 with PSRAM  
**Target**: Next-gen compact audio module with enhanced processing  
**Features**: RGB LED, IR receiver, PSRAM support

**Configurations:**
- `audio-brick-s3-idf.yaml` - Standard media player
- `audio-brick-s3-idf-snapclient.yaml` - Snapcast client
- `audio-brick-s3-idf-sendspin.yaml` - Sendspin synchronized playback
- `audio-brick-s3-idf-voice-assist.yaml` - Local voice assistant (wake word + media player with ducking)
- `audio-brick-s3-idf-voice-assist-sendspin.yaml` - Voice assistant combined with Sendspin multi-room playback
- `audio-brick-s3-idf-sendspin-duplex.yaml` - ⚠️ **Experimental/debug.** Sendspin player *and* Sendspin source on one hub: normal playback plus the onboard microphone streamed into Music Assistant as an input (see [Sendspin Duplex](#sendspin-duplex-player-and-mic-source-on-one-board))

All examples allow 3 DSP configurations:

- 15-band EQ in ganged mode (both channels share DSP settings)
- 15-band Bi-amp (individual EQ per channel)
- Filter presets - allow applying 4th-order low or high frequency filters (60-150 Hz), mainly for bi-amp subwoofer/satellite use

<img width="923" height="1224" alt="image" src="https://github.com/user-attachments/assets/e36a8df6-e476-4d3b-afdf-12fc9db4cc66" />

#### Audio Brick TAS58XX driver

There is a new driver in development that supports both TAS5805M and TAS5825M DACs with a few extra DSP options. At the moment, it allows to configure 3 distinct EQ modes:

- 15-band EQ (ganged), similar to what was available for TAS5805M driver

<img width="374" height="944" alt="image" src="https://github.com/user-attachments/assets/6ef6dd41-05f2-467b-b027-c4c89d00696e" />

- 15-band EQ (individual controls per channel), allows you to fine-tune speakers in assymethrical setup

<img width="443" height="1132" alt="image" src="https://github.com/user-attachments/assets/f056cda6-a997-4b1d-a702-898c930a6932" />

- High/Low frequency profiles for bi-amp config, allows to filter out subwoofer and satellite channels with specific frequency in 60..150Hz range with 10Hz steps.

<img width="504" height="1039" alt="image" src="https://github.com/user-attachments/assets/ae53213c-0a28-4ed2-bed6-9dbcd960a8c6" />

The new driver also allows to adjust gain for both channels, which is essentially a balance for speakers that have different sensitivity and impedance.

---

### 8. HiFi-Esparagus-S3

**MCU**: ESP32-S3 with PSRAM
**DAC**: PCM5100 (I2S)
**Target**: Compact, low-cost media link with line-level output, upgraded with a front-facing I2S microphone for voice assistant use cases
**Features**: RGB LED, IR receiver, I2S microphone, optional SPI display

**Configurations:**
- `hifi-esparagus-s3-idf.yaml` - Standard media player with mixer/resampler
- `hifi-esparagus-s3-idf-snapclient.yaml` - Snapcast client (basic)
- `hifi-esparagus-s3-idf-snapclient-with-dsp.yaml` - Snapcast client with software DSP controls
- `hifi-esparagus-s3-idf-sendspin.yaml` - Sendspin synchronized playback
- `hifi-esparagus-s3-idf-voice-assist.yaml` - Local voice assistant (wake word + media player with ducking)
- `hifi-esparagus-s3-idf-voice-assist-sendspin.yaml` - Voice assistant combined with Sendspin multi-room playback
- `hifi-esparagus-s3-idf-sendspin-duplex.yaml` - ⚠️ **Experimental/debug.** Sendspin player *and* Sendspin source on one hub: normal playback plus the onboard microphone streamed into Music Assistant as an input (see [Sendspin Duplex](#sendspin-duplex-player-and-mic-source-on-one-board))

See [Home Assistant: HiFi-Esparagus-S3](../../README.md#home-assistant-hifi-esparagus-s3) in the main README for flashing notes specific to this board's USB-only Revision H.

---

### 9. Esparagus Audio Brick Dual S3

**DAC**: 2x TAS5825M (I2C + I2S) with built-in DSP, both DACs share the same I2S bus for perfect sync
**MCU**: ESP32-S3 with PSRAM
**Target**: DIN-rail audio module with two DACs, supporting 2.1 (subwoofer + stereo satellites) or 4.0 (four full-range channels) speaker layouts, tied to the same I2S signal (DSP settings per DAC can be configured independently)
**Features**: RGB LED, optional SPI TFT display, optional fan control

**Configurations:**
- `audio-brick-dual-s3-media-player.yaml` - Standard media player, selectable 2.1 (PBTL subwoofer + BTL stereo) or 4.0 (four BTL channels) DAC layout
- `audio-brick-dual-s3-sendspin-2.1.yaml` - Sendspin synchronized playback, 2.1 DAC layout
- `audio-brick-dual-s3-sendspin-4.0.yaml` - Sendspin synchronized playback, 4.0 DAC layout

---

### 11. Amped-Esparagus-Plus-S3

**MCU**: ESP32-S3 with PSRAM
**DAC**: PCM5122 (I2C + I2S), TPA3118 amp
**Target**: Amped-Esparagus grows an S3 front-facing I2S microphone, rotary encoder, and optional SPI TFT display, for setups that want voice assist or an on-device display alongside synchronized multi-room playback
**Features**: RGB LED, IR receiver, rotary encoder, I2S microphone, optional SPI TFT display

**Configurations:**
- `amped-esparagus-plus-s3.yaml` - Standard media player with mixer/resampler
- `amped-esparagus-plus-s3-snapclient.yaml` - Snapcast client
- `amped-esparagus-plus-s3-sendspin.yaml` - Sendspin synchronized playback
- `amped-esparagus-plus-s3-voice-assist.yaml` - Local voice assistant (wake word + media player with ducking)
- `amped-esparagus-plus-s3-voice-assist-sendspin.yaml` - Voice assistant combined with Sendspin multi-room playback
- `amped-esparagus-plus-s3-sendspin-duplex.yaml` - ⚠️ **Experimental/debug.** Sendspin player *and* Sendspin source on one hub: normal playback plus the onboard microphone streamed into Music Assistant as an input (see [Sendspin Duplex](#sendspin-duplex-player-and-mic-source-on-one-board))

Only the Sendspin configuration ships as a factory/OTA image today (see the web installer); the other variants are dev configs, flashed and adopted via the ESPHome Dashboard.

---

### 12. Louder-Esparagus-Plus-S3

**MCU**: ESP32-S3 with PSRAM
**DAC**: TAS5825M (I2C + I2S) with built-in DSP
**Target**: Sister board to Amped-Esparagus-Plus-S3, sharing the same S3 front-facing I2S microphone, rotary encoder, and optional SPI TFT display, but built around Louder-Esparagus's TAS5825M DSP DAC instead, for setups that want DSP capabilities alongside voice assist or an on-device display
**Features**: RGB LED, IR receiver, rotary encoder, I2S microphone, optional SPI TFT display

**Configurations:**
- `louder-esparagus-plus-s3.yaml` - Standard media player with mixer/resampler
- `louder-esparagus-plus-s3-snapclient.yaml` - Snapcast client
- `louder-esparagus-plus-s3-sendspin.yaml` - Sendspin synchronized playback
- `louder-esparagus-plus-s3-voice-assist.yaml` - Local voice assistant (wake word + media player with ducking)
- `louder-esparagus-plus-s3-voice-assist-sendspin.yaml` - Voice assistant combined with Sendspin multi-room playback
- `louder-esparagus-plus-s3-sendspin-duplex.yaml` - ⚠️ **Experimental/debug.** Sendspin player *and* Sendspin source on one hub: normal playback plus the onboard microphone streamed into Music Assistant as an input (see [Sendspin Duplex](#sendspin-duplex-player-and-mic-source-on-one-board))

Only the Sendspin configuration ships as a factory/OTA ESPHome image today (see the web installer); the other ESPHome variants are dev configs, flashed and adopted via the ESPHome Dashboard. A Squeezelite-ESP32 build (16-bit and 32-bit) is also available from the web installer.

---

### 13. Amped-Esparagus (rev M)

**DAC**: PCM5100 (I2S) + TPA3118 amplifier (rev M)
**Target**: Latest classic-ESP32 revision of Amped-Esparagus — fixes the TPA3128 pop/static errata and swaps the OLED for a SPI TFT display, kept in its own directory since its pinout and display hardware diverge from the rev E-K boards in [4. Amped-Esparagus](#4-amped-esparagus)
**Features**: RGB LED, IR receiver, rotary encoder, optional Ethernet (W5500), optional SPI TFT display

**Configurations:**
- `amped-esparagus-idf-m.yaml` - Standard media player with amplifier
- `amped-esparagus-idf-m-snapclient.yaml` - Snapcast client, 2 variations - basic once and with software DSP controls
- `amped-esparagus-idf-m-sendspin.yaml` - Sendspin synchronized playback

Only the Sendspin configuration ships as a factory/OTA ESPHome image today (see the web installer); the other ESPHome variants are dev configs, flashed and adopted via the ESPHome Dashboard. A Squeezelite-ESP32 build (16-bit and 32-bit) is also available from the web installer.

---

### 14. Esparagus Audio Brick TAS5828M (prototype)

**MCU**: ESP32 (rev 3.1) with PSRAM
**DAC**: TAS5828M (I2C + I2S) with built-in DSP, strapped to I2C address `0x60`, wired PBTL for single-channel mono
**Target**: Prototype mono brick — one high-power PBTL channel plus active cooling, driven by the DAC's own over-temperature flags
**Features**: PWM cooling fan, filter-preset DSP

**Configurations:**
- `audio-brick-tas5828-sendspin.yaml` - Sendspin synchronized playback, no RGB LED

Prototype board, so a few things differ from the shipping bricks:

- The TAS5828M is driven by the `tas58xx` component as a `TAS5825M`; the two are register-compatible for this init sequence and DSP path.
- Because the DAC is not on the part's default address, this config needs `tas58xx_branch: dev`. On the component's `main` branch an explicit `address:` is silently replaced with the variant default (`0x4C`), and the DAC then NACKs every register access — the symptom is `Error setup failed: 2` right after a successful I2C bus scan at `0x60`.
- `dac_mode: PBTL` with `mixer_mode: MONO`, so only the left-channel DSP entities are configured. The `dev` branch rejects `channel_volume_right` and `eq_preset_right_channel` in PBTL mode, which is also why this board keeps its `audio_dac:` block inline instead of pulling in one of the shared `dac-tas58xx*.yaml` packages — those declare the right-channel entities unconditionally.
- The cooling fan is driven from the DAC's over-temperature flags via `dac-tas58xx-addon-fan.yaml`.
- Ethernet pins are present in the substitutions but no `ethernet:` block is enabled; the board runs on Wi-Fi.

---

## Configuration Variants

### Standard Media Player

**Files**: `*-idf.yaml`

Full-featured ESPHome media player with:

- Native Home Assistant integration
- Media player controls (play/pause/volume)
- Mixer and resampler for announcements
- Text-to-speech (TTS) support, with ducking (lowers background music during announcements)
- IR remote control
- RGB LED status indicator

**Best for**: General Home Assistant integration, TTS announcements, standard audio playback

<img width="854" height="1168" alt="image" src="https://github.com/user-attachments/assets/047d8522-06d5-46bc-834f-3104928591a5" />

---

### Snapclient

**Files**: `*-snapclient.yaml`

Snapcast client implementation with enhanced features:
- Synchronized multi-room audio playback
- 18-band equalizer (software DSP controls, works on every board)
  - Frequencies: 40, 50, 60, 70, 80, 90, 100, 110, 120, 130, 140, 200, 315, 500, 800, 1250, 2000, 5000 Hz
  - Range: -15dB to +15dB per band
- Perfect audio synchronization across multiple devices
- Low latency streaming

**Best for**: Multi-room synchronized audio with a central Snapcast server

**Requirements**: Snapcast server (can run in Home Assistant add-on)

**Drawbacks**: Very much experimental at the moment
- do not support hardware mute
- do not support voice announcements
- limitations when using together with TAS58xx DSP (may not apply EQ if it starts without audio)
- do not support displaying audio title
- do not allow control volume from the snapclient node

<img width="872" height="1160" alt="image" src="https://github.com/user-attachments/assets/6117be69-e20f-41f3-be36-fae996044c8e" />

---

### Sendspin

**Files**: `*-sendspin.yaml`

Sendspin synchronized audio playback:

- Multi-room synchronized playback
- ESPHome native implementation
- Simplified setup compared to Snapcast
- Direct integration with Home Assistant
- Very much experimental (in beta currently)
- Allows pulling title, artist, and controlling playback

**Best for**: Multi-room audio without external server infrastructure

**Note**: Experimental feature, firmware version 2026.2.0+ required

<img width="846" height="1198" alt="image" src="https://github.com/user-attachments/assets/54a9b535-8296-4267-bf6b-4abd00b070f8" />

#### 24-bit playback

Sendspin plays 16-bit audio by default. To play 24-bit, set this in the device config's `substitutions:`:

```yaml
substitutions:
  audio_bits_per_sample: "24"
```

That runs the Sendspin decoder, the media resampler and the mixer at 24 bits, and sends the audio to the DAC in 32-bit I2S slots. Announcements and TTS stay 16-bit; the mixer converts them. Set `"16"` to go back. The Louder Esparagus Plus S3 Sendspin configs default to `"24"`.

Before switching a board, keep in mind:

- **TAS5805M / TAS5825M**: read 32-bit slots without any driver change. Tested on the TAS5825M (Louder Esparagus Plus S3).
- **PCM5122**: the `dac-pcm5122` packages switch the DAC's word length along with the setting. A config that sets up its own PCM5122 has to set `bits_per_sample: 32bit` on it, or the DAC keeps only the top 16 bits.
- **MA12070P**: already runs 32-bit slots; only the mixer and decoder change.
- **MAX98357A** and other DACs without a driver detect the slot width themselves, but gain little from 24-bit.
- **Classic ESP32 (no S3)**: 24-bit costs more CPU and internal RAM. Test it on the board before relying on it.

#### Pairing with Music Assistant

Music Assistant 2.11 and newer can *pair* with a Sendspin player, so the player trusts that server from then on. The Sendspin configs support this with a 6-digit pairing code that the device shows in Home Assistant.

**Pairing is optional.** The configs keep unpaired (guest) access on, so Music Assistant can still play on the device without pairing, just as before. You only need the code if you want to pair the player instead of using it as a guest.

To pair a player:

1. Install the current config on the device again, so it gets the new **Sendspin Pairing Code** sensor. The configs pull their packages from GitHub, and ESPHome caches them for up to a day, so on an existing install the sensor can take that long to appear.
2. Start pairing the player in Music Assistant. When it asks for a pairing code, open the device in Home Assistant (Settings → Devices & services → ESPHome) and read the **Sendspin Pairing Code** sensor.
3. Enter the 6-digit code in Music Assistant. The sensor clears once pairing is done.

The sensor is empty whenever no pairing is in progress. After 20 wrong codes in a row the device stops accepting new attempts; restart it to try again.

Without Home Assistant there is currently no way to read the code: it isn't logged, and these configs don't show it on a display yet. In that case keep using the player unpaired.

#### Sendspin Duplex: Player and Mic Source on One Board

**Files**: `*-sendspin-duplex.yaml` - ⚠️ **experimental/debug, not product configurations**

Every board with an onboard I2S microphone has a duplex config that gives it *both* Sendspin roles on one hub: the usual synchronized player, plus the microphone offered to Music Assistant as a *source* that can be routed to any other player or group. Music Assistant sees one device it can both play to and pull audio from. These configs are test benches for two open questions: how each board's mic sounds as a Sendspin source, and whether a single ESP32-S3 has the CPU, PSRAM and Wi-Fi headroom to stream audio both ways at once.

| Board | Config | Mic | I2S channel |
| --- | --- | --- | --- |
| Echo Solo | `10-echo-solo/echo-solo-idf-sendspin-duplex.yaml` | I2S MEMS | right |
| Echo Duo | `6-echo-duo/echo-duo-idf-sendspin-duplex.yaml` | I2S MEMS | right |
| HiFi-Esparagus-S3 | `8-hifi-esparagus-s3/hifi-esparagus-s3-idf-sendspin-duplex.yaml` | ICS-43432 | right |
| Audio Brick S3 | `5-audio-brick-s3/audio-brick-s3-idf-sendspin-duplex.yaml` | ICS-43434 (on the schematic, not on the standard BOM: check that it is fitted) | left |
| Amped-Esparagus-Plus-S3 | `11-amped-esapragus-plus-s3/amped-esparagus-plus-s3-sendspin-duplex.yaml` | ICS-43432 | right |
| Louder-Esparagus-Plus-S3 | `12-louder-esparagus-plus-s3/louder-esparagus-plus-s3-sendspin-duplex.yaml` | ICS-43432 | right |

Each one takes the player side unchanged from the board's `*-sendspin.yaml` (the `audio.yaml` + `sendspin.yaml` + DAC package stack) and adds a second I2S bus for the microphone plus a `source:` block on the same `sendspin:` hub. The capture side is inlined in each config rather than packaged, so the experiment cannot break the shipping configs. To keep the moving parts down, optional peripherals that share pins or the SPI bus (Ethernet, displays, IR receiver) are left out and Wi-Fi is the only network; each config lists what was dropped and where to copy it back from.

Extra entities beyond the usual Sendspin player set:

| Entity | What it does |
| --- | --- |
| **Mic Source Streaming** (binary sensor) | On while the server is actually pulling audio from the mic. Read from the hub, so it stays right across reconnects. |
| **Mic Signal** (switch) | The source's "something is playing here" hint to the server. Starts on; turn it off to see how the server handles a source going quiet. |
| **Mic Mute** (switch) | Mutes the mic in the driver while the stream keeps running - separates a dead capture path from a mic that hears nothing, and breaks a feedback loop without ending the test. |
| **Unpaired Access** (switch) | Lets Music Assistant connect without pairing. Starts on, matching the shipping configs. |

Notes for whoever runs them:

- **Don't route the mic to the same board's player.** The speakers feed straight back into the mic. Send the mic to a *different* player (or a group that excludes this one) and play music to this board from elsewhere - which is also what makes it a genuine duplex test rather than a loopback.
- **Node names end in `-duplex`** (for example `louder-esparagus-plus-s3-duplex`), so an experiment can run next to a production board without colliding in mDNS or Home Assistant. The model reported to the Sendspin server is still the board's own name.
- **Loud static means the wrong I2S channel.** These mics drive only the half of the I2S frame their L/R strap selects and leave the other half floating. If the stream is pure noise, flip `i2s_mic_channel` between `left` and `right`.
- **Watch the diagnostics** while both directions run: Loop Time, Heap Free, Heap Max Block, Free PSRAM and CPU Temperature. They ship `disabled_by_default`, so enable them on the device page - no reflash needed.
- **Knobs in `substitutions:`** if it runs out of road: `source_bits_per_sample` and `source_gain_factor` (a MEMS mic is quiet once converted down to 16 bits; the configs start at 64, the value tuned on the sister Louder-ESP32-Pro board's ICS-43432, and it has not yet been tuned on these boards). `mic_sample_rate` is 48000 and should not go to a voice rate to save CPU - the ICS-4343x mics need a 64 × fs bit clock and are specified only from the low 20s of kHz upwards, so 32000 is the lowest sane step. The Wi-Fi and TCP buffer sizes in `sdkconfig_options` are the next thing to look at if capture stutters while playback runs.
- **Requires ESPHome 2026.11.0 or later** for the Sendspin source role.
- The Audio Brick Dual S3 also has a mic footprint on its schematic, but its mic pins are not confirmed yet, so it has no duplex config.

---

### Voice Assistant

**Files**: `*-voice-assist.yaml`, `*-voice-assist-sendspin.yaml`

Local, off-grid voice assistant implementation for Home Assistant's Assist pipeline:

- On-device wake word detection
- Media player with ducking (announcements/responses lower background music)
- RGB LED status indication for listening/thinking/speaking states
- The `-sendspin` variant layers Sendspin multi-room playback on top of the voice pipeline

**Best for**: An off-grid, Alexa-like voice experience tied directly into Home Assistant

**Requirements**: ESP32-S3 board with an onboard or header-connected I2S microphone (currently HiFi-Esparagus-S3 and Audio Brick S3)

**Drawbacks**: Only available on ESP32-S3 boards; still an early feature and setup is more involved than the other variants

---

## Quick Start

1. **Choose your hardware variant** from the directories:
   - `1-hifi-esparagus/`
   - `2-loud-esparagus/`
   - `3-louder-esparagus/`
   - `4-amped-esapragus/`
   - `5-audio-brick/` or `5-audio-brick-s3/`
   - `8-hifi-esparagus-s3/`
   - `9-audio-brick-dual-s3/`
   - `11-amped-esapragus-plus-s3/`
   - `12-louder-esparagus-plus-s3/`
   - `13-amped-esapragus-m/`
   - `14-audio-brick-tas5828-prototype/`

2. **Choose your configuration variant**:
   - Standard: `*-idf.yaml`
   - Snapclient: `*-snapclient.yaml`
   - Sendspin: `*-sendspin.yaml`
   - Voice Assistant (ESP32-S3 boards only): `*-voice-assist.yaml`

3. **Configure secrets** (see [Secrets Management](#secrets-management))

4. **Build and flash** (see [Building and Flashing](#building-and-flashing))

---

## Building and Flashing

### Using VS Code Tasks (Fast, as long as you have good hardware)

The project includes VS Code tasks for building with Docker:

1. Open any configuration YAML file
2. Run task: `Tasks > Run Build Task > ESPHome: Build Current File (Stable)`
3. For OTA updates: `ESPHome: Build and Upload OTA (Stable)`

### Using Docker CLI

```bash
# Build
docker run --rm \
  -v "$(pwd)/1-hifi-esparagus:/config" \
  -v "$(pwd)/packages:/config/packages" \
  -v "$(pwd)/secrets/secrets.yaml:/config/secrets.yaml" \
  -v "$(pwd)/.esphome-cache:/cache" \
  -e PLATFORMIO_BUILD_CACHE_DIR=/cache/.pio-cache \
  -it esphome/esphome:latest \
  compile /config/hifi-esparagus-idf.yaml

# Upload via OTA
docker run --rm \
  --network=host \
  -v "$(pwd)/1-hifi-esparagus:/config" \
  -v "$(pwd)/packages:/config/packages" \
  -v "$(pwd)/secrets/secrets.yaml:/config/secrets.yaml" \
  -it esphome/esphome:latest \
  run /config/hifi-esparagus-idf.yaml --device OTA
```

### Initial Flash via Serial

For first-time setup, flash via USB:

```bash
docker run --rm \
  --device=/dev/ttyUSB0 \
  -v "$(pwd)/1-hifi-esparagus:/config" \
  -v "$(pwd)/packages:/config/packages" \
  -v "$(pwd)/secrets/secrets.yaml:/config/secrets.yaml" \
  -it esphome/esphome:latest \
  run /config/hifi-esparagus-idf.yaml --device /dev/ttyUSB0
```

### GitHub Actions CI/CD

The project includes automated build pipeline (`.github/workflows/build-esphome.yml`) that:
- Automatically discovers all configuration files
- Builds all variants in parallel on pull requests
- Uses caching for faster builds

---

## Configuration

### Customizing Device Name

Each configuration file has substitutions at the top:

```yaml
substitutions:
  name: hifi-esparagus  # Change this to your device name
  friendly_name: Hifi-Esparagus  # Change this to friendly name
```

The name must be unique on your network, so change it if you build the same config for more than one board.

If a device already runs a config with a different name (for example `esphome-web-xxxxxx`), it can't be found under the new name until the update is installed. Do that first OTA using its current address, either with `esphome run <config>.yaml --device <ip-address>` or by temporarily setting `wifi: use_address: <ip-address>`.

### Customizing Pinout

All GPIO pins are defined in the `substitutions:` section. Modify these if you have your own hardware:

```yaml
substitutions:
  i2s_lrclk_pin: GPIO25
  i2s_bclk_pin: GPIO26
  i2s_dout_pin: GPIO22
  # ... more pins
```

### Choosing the TAS58xx EQ Layout

TAS58xx boards ship three EQ layouts and select one with a substitution, so you
can switch without editing the package list:

```yaml
substitutions:
  tas58xx_eq: ganged   # ganged | biamp | presets
```

| value | package | what you get |
|---|---|---|
| `ganged` (default) | `dac-tas58xx.yaml` | one 15-band EQ applied to both channels |
| `biamp` | `dac-tas58xx-biamp.yaml` | independent 15-band EQ per channel |
| `presets` | `dac-tas58xx-presets.yaml` | 4th-order high/low filter presets for bi-amp setups |

An unknown value fails the build rather than silently falling back.

This matters most if you flashed a factory image and adopted the device in the
ESPHome dashboard: the config you own is a thin wrapper that imports the board
config as a package, so `substitutions:` is the only part you can change. Every
other `tas58xx_*` knob overrides the same way. A subwoofer driving a single
bridged driver, for example:

```yaml
substitutions:
  tas58xx_eq: ganged
  tas58xx_dac_mode: PBTL      # bridge both channels into one
  tas58xx_mixer_mode: MONO
  tas58xx_analog_gain: 0db
  tas58xx_volume_max: 15dB
  tas58xx_volume_min: -45dB
```

Note on PBTL: these three packages declare the right-channel entities
unconditionally, which the `tas58xx` component's `dev` branch rejects in PBTL
mode. With the default `tas58xx_branch: main` the combination above is fine; if
you switch that substitution to `dev`, configure `audio_dac:` inline instead
(see the Audio-Brick TAS5828 notes above).

### Optional Hardware Feature Toggles

A board variant or DIY build may be missing the RGB LED, IR receiver, or W5500 Ethernet module, or may have an OLED or TFT screen wired up that the stock config leaves out. Rather than copying a config into your own YAML and editing the `packages:` block — which cuts you off from upstream updates — set the feature toggles and keep importing the config as a package:

```yaml
substitutions:
  name: my-player
  enable_lan: "false"     # no W5500 Ethernet module fitted
  enable_oled: "true"     # SH1106 OLED wired to the SPI pins

packages:
  sonocotta_base:
    url: https://github.com/sonocotta/esparagus-media-center
    ref: main
    files:
      - firmware/esphome/5-audio-brick/audio-brick-idf-sendspin.yaml
```

Every board config carries the toggles its board actually supports — check the `# ===== Optional Hardware Feature Toggles =====` block at the top of the file you are importing. Setting a toggle a config does not define is harmless but does nothing.

| Toggle | Default | Controls |
| --- | --- | --- |
| `enable_led` | `"true"` | WS2812 RGB LED on `rgb_led_pin`, and the playback handlers that drive it |
| `enable_ir` | `"true"` | IR receiver on `ir_rx_pin` |
| `enable_lan` | `"true"` | W5500 Ethernet, its diagnostic sensors, and the `network: priority:` list |
| `enable_oled` | `"false"` | SH1106 OLED — clock when idle, track info when playing |
| `enable_tft` | `"false"` | SPI TFT display, with the clock idle screen |

Defaults follow what an Esparagus board carries **as shipped**: the RGB LED, IR receiver and W5500 Ethernet are populated, so those default to `"true"` and a build behaves exactly as it did before the toggles existed. The OLED and TFT are optional add-ons you wire yourself, so they default to `"false"`.

> The sister repository [esp32-audio-dock](https://github.com/sonocotta/esp32-audio-dock) uses the same toggle names with different defaults — there only `enable_ir` is on, because the LED, Ethernet and displays are add-on modules on those boards.

Notes:

- A disabled feature is **not compiled in at all**. ESPHome expands the substitution expressions in the `files:` paths before fetching them, so the "off" branch resolves to `packages/empty.yaml`, which contributes nothing. There is no GPIO claimed, no entity published and no flash spent.
- Values are accepted quoted or bare (`"false"`, `false`, `no`); anything that is not `true` (case-insensitive) disables the feature.
- `enable_lan`, `enable_oled` and `enable_tft` are **mutually exclusive** — at most one may be on. The W5500 and both displays are wired to the same SPI pins, and the W5500 drives clk/mosi/miso itself rather than sharing the `spi:` component the display packages declare. Turning on two aborts the build with a message naming the conflict, instead of failing later on a pin assignment.
- `enable_lan: "false"` also collapses the `network: priority:` list to Wi-Fi alone, since that list may only name interfaces that are actually configured.
- `enable_led: "false"` also swaps `sendspin.yaml` for `sendspin-no-light.yaml`, or `media-player.yaml` for `media-player-no-light.yaml`, because the default playback handlers reference the LED by ID and that has to resolve at compile time. The snapclient configs need no swap — they never touch the LED.

Where the toggles are **not** offered, and why:

- **Configs that include `sendspin-addon-rotary.yaml` or `voice-assist-sendspin.yaml` have no `enable_led`.** Both `!extend` `rgb_front_led` — the rotary encoder uses it as its volume indicator and the voice assistant as its only state feedback — and there is no no-light variant of either. The LED is required rather than optional on those builds, and the config says so next to `light.yaml`. Their other toggles work normally.
- **The `*-display.yaml` configs have no `enable_tft` or `enable_oled`.** They exist precisely to drive the TFT, so the display stays unconditional there. Use the plain config with `enable_tft: "true"` if you would rather switch it from your own YAML.
- **`distribution/*.yaml`** is deliberately untouched. Those are the build inputs for the shipped factory images, which each ship one fixed hardware shape; they are not meant to be imported as packages.

### Advanced Configuration

Most functionality is imported from packages. To customize:

1. **Shared packages** (used by all devices): `packages/audio.yaml`, `packages/oled.yaml`
2. **DAC-specific packages**: `packages/audio-external-dac.yaml`, `packages/audio-external-dac.yaml`
3. **Feature packages**: `packages/sendspin-*.yaml`, `packages/ethernet-w5500.yaml`

Feel free to experiment with IR/RGB/Rotary/OLEd configuration. I on;y provide most basic configuration to get you started. Don't hesitate to extend it.

---

## Secrets Management

### Setup Secrets File

These configs use the stock ESPHome secret names, so if you already run ESPHome
(the dashboard, the Home Assistant add-on, or the CLI) your existing
`secrets.yaml` most likely already has the Wi-Fi keys and the configs compile
without any edits. Only `ota_password` may need adding.

1. Copy the example: `cp secrets/secrets.yaml.example secrets/secrets.yaml`
2. Edit `secrets/secrets.yaml` with your credentials:

```yaml
# Wi-Fi credentials
wifi_ssid: "YourWiFiSSID"
wifi_password: "YourWiFiPassword"

# Password used for over-the-air (OTA) updates
ota_password: "YourOTAPassword"
```
---

## Package System

The package system promotes code reusability across different hardware variants:

### Core Packages (all devices)

- **`audio.yaml`**: Base audio configuration, media player, mixer, resampler
- **`light.yaml`**: RGB LED support (WS2812)
- **`ir_receiver.yaml`**: Infrared remote control

### DAC-Specific Packages

- **`audio-addon-external-dac.yaml`**: Wires an external I2C DAC into the shared audio pipeline
- **`dac-tas58xx.yaml`**: TAS58xx with 15-band EQ in ganged mode (both channels share settings)
- **`dac-tas58xx-biamp.yaml`**: TAS58xx with individual 15-band EQ per channel
- **`dac-tas58xx-presets.yaml`**: TAS58xx with 4th-order high/low filter presets for bi-amp setups

  These three are mutually exclusive and chosen by the `tas58xx_eq`
  substitution (`ganged` / `biamp` / `presets`) rather than by editing the
  package list - see [Choosing the TAS58xx EQ Layout](#choosing-the-tas58xx-eq-layout).
- **`dac-tas58xx-dual-2.1.yaml`** / **`dac-tas58xx-dual-4.0.yaml`**: Two TAS58xx DACs on one I2S bus, at `0x4c` and `0x4d`
- **`dac-pcm5122.yaml`** / **`dac-pcm5122-dsp.yaml`**: PCM5122 I2C DAC, with and without software DSP controls
- **`dac-switch.yaml`**: DAC enable/disable switch

TAS58xx addons, each layered on top of one of the `dac-tas58xx*.yaml` packages:

- **`dac-tas58xx-addon-address.yaml`**: Overrides the DAC's I2C address from the `tas58xx_address` substitution, for a board strapped to something other than the part's default (`0x2D` for TAS5805M, `0x4C` for TAS5825M). Leave it out and the component keeps picking the address from `tas58xx_variant`, so existing configs are unaffected. Requires `tas58xx_branch: dev` — the `main` branch discards an explicit address.
- **`dac-tas58xx-addon-fan.yaml`**: Runs the `fan_pwm` output at `tas58xx_fan_level` (default `100%`) while the DAC reports an over-temperature warning or shutdown, and stops it once both clear. Needs one of the fan packages, and the board's `binary_sensor` block must give both fault sensors ids (`over_temperature_warning` and `over_temperature_shutdown` — the `dac-tas58xx*.yaml` packages already set the first).

### Feature Packages

- **`ethernet-w5500.yaml`**: W5500 Ethernet module support
- **`oled.yaml`**: SSD1306 OLED display
- **`sendspin-*.yaml`**: Sendspin multi-room audio variants
- **`fan.yaml`**: PWM cooling fan on `fan_pwm` plus a tacho RPM sensor
- **`fan-dumb.yaml`**: PWM cooling fan on `fan_pwm` only, for boards with no tacho feedback

### Using Packages

Packages are imported at the top of each config file:

```yaml
packages:
  audio: !include ../packages/audio.yaml
  light: !include ../packages/light.yaml
```

This keeps device-specific configs clean and maintainable.

---

## Additional Resources

- **Main Project**: [Esparagus Media Center Repository](../../README.md)
- **ESPHome Documentation**: https://esphome.io
- **Home Assistant**: https://www.home-assistant.io
- **Snapcast**: https://github.com/badaix/snapcast
- **Discord Community**: Join our [Discord](https://discord.gg/PtnaAaQMpS) for support

---

## Contributing

ESPHome is very dynamic ecosystem at the moment, when it comes to Sendspin, things are changing literally every day. Found an issue - let me know, create PR, create issue. Help others to figure it out.

---

## License

See [LICENSE](../../LICENSE) in the root directory.
