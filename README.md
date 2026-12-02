# homeassistant-config

A public repo for sharing various Home Assistant configs.

| File | What it is |
|------|------------|
| [`waveshare-s3-audio-voice.yaml`](waveshare-s3-audio-voice.yaml) | ESPHome voice satellite for the Waveshare ESP32-S3-AUDIO-Board |
| [`.common.yaml`](.common.yaml) | Shared ESPHome base (Wi-Fi, API, OTA, web server, time, uptime, restart) that the device configs include |

---

## Waveshare ESP32-S3-AUDIO-Board voice satellite

Turns the Waveshare ESP32-S3-AUDIO-Board into a Home Assistant Assist satellite that behaves as much like the
Home Assistant Voice Preview Edition (VPE) as the hardware allows.

### Features

- **On-device wake word** (microWakeWord): "Okay Nabu" or "Hey Jarvis".
- **Full-duplex audio** (ESPHome 2026.11 `i2s_audio` `full_duplex`). The mic
  keeps listening while the speaker plays, so the wake word works during
  replies, announcements and music, and saying it silences a ringing timer.
- **Wake chime**: the VPE wake sound, played while Assist is already
  listening, so there's no wait before you talk.
- **Voice timers**: an LED-ring countdown arc that drains one LED at a time,
  and a repeating alarm when the timer finishes.
- **VPE-style LED ring** for every Assist state, with a colour you pick in HA
  (see below).
- **Media player**: announcements duck any music that's playing.
- **Hardware keys**: Volume +, Action, Volume −.
- **Mic mute** with a chime, and click-free speaker amplifier control.

### Hardware

ESP32-S3R8 (16 MB flash, 8 MB octal PSRAM), ES7210 mic ADC, ES8311 speaker DAC,
TCA9555 I/O expander (keys and amplifier enable), and a 7-LED WS2812 ring.
The pin map is in the `substitutions:` block at the top of the file. Change it
only if your board revision differs.

### Requirements

- **ESPHome 2026.11 or newer.** Full duplex and a 2026.11 API change are
  required; older versions won't compile it.
- `.common.yaml` from this repo (or your own with the same pieces) next to
  the device file.
- A `secrets.yaml` with:

  ```yaml
  wifi_ssid: "..."
  wifi_password: "..."
  api_key: "..."        # 32 random bytes, base64: openssl rand -base64 32
  web_username: "..."
  web_password: "..."
  ```

  OTA updates are encrypted with `api_key`. There's no separate OTA password
  (see the comment in `.common.yaml` if you're moving devices over from
  `password:`).

### Setup

1. Copy `waveshare-s3-audio-voice.yaml` and `.common.yaml` into your ESPHome
   config folder.
2. Set `name` and `friendly_name` in `substitutions:`. Optionally change the
   default ring colour (`accent_default` plus its `_r`/`_g`/`_b` values).
3. Flash the first time over USB, then adopt the device in Home Assistant.
   Later updates go over Wi-Fi.
4. Choose an Assist pipeline for the satellite in HA as usual.

**Running more than one?** Move everything from `esphome:` down into a shared
package file. Then give each device a short file that sets its `name`,
`friendly_name` and `accent_default*` substitutions and includes `.common.yaml`
and that package. Fixes then go in one place.

### LED ring

| State | Ring |
|-------|------|
| Idle | Off, or the timer countdown arc while a timer is running |
| Waiting for / hearing you | Assist colour, solid 70% (steady until you stop talking) |
| Thinking | Assist colour, fast pulse |
| Replying | Assist colour, bright solid |
| Timer finished | Red, fast pulse (overrides everything) |
| Muted | Dim red |
| Error | Red |
| Not connected to HA | Dim orange |

The ring doesn't change when HA reports it heard speech. That event arrives a
beat late, and a brightening ring made it feel like your first words had been
missed.

The **timer arc** drains counter-clockwise starting from LED index 4, like a
gauge going down when the board stands with its power plug at the bottom.
Change `first_to_fade` in the "Timer" light effect to start somewhere else.
A paused timer shows dimmed.

### Controls in Home Assistant

| Entity | Type | What it does |
|--------|------|--------------|
| Media Player | media player | Volume, announcements, music |
| Status Ring | light | The LED ring (driven automatically) |
| Microphone Mute | switch | Mutes the mic (zeroes the ES7210 gain) |
| Assist Light Color | select | Ring colour for the Assist states |
| Timer Light Color | select | Countdown arc colour, or "Match Assist" (default White) |
| Wake chime | switch | Chime on wake word (default on) |
| Mute chime | switch | Sound when muting and unmuting (default on) |
| Microphone Gain | number | ES7210 mic gain, 0–37.5 dB (default 24) |
| Amplifier | switch | Speaker amp. Managed automatically, so a manual toggle is overridden |
| Key: Volume Up / Action / Volume Down | binary sensors | Physical keys |
| Factory Reset | button | Disabled by default |

**Action key:** silences a ringing timer, otherwise starts Assist, or stops it
if it's already running.

### Things to know

- **All audio plays at 16 kHz mono.** Full duplex needs the mic and speaker
  at the same rate, and the wake word needs 16 kHz. That's fine for speech and
  chimes, but music sounds noticeably duller. HA is asked for 16 kHz streams,
  so the ESP doesn't have to convert them.
- **There's no echo cancellation.** The wake chime overlaps the start of what
  you say. Speech-to-text has handled that fine, but if the first word is ever
  misheard, waiting for the chime to finish before starting Assist fixes it
  (at the cost of about half a second per wake).
- **Timers live in Home Assistant.** If the satellite reboots, the arc goes
  dark, but the timer keeps running in HA and can still be cancelled by
  voice. Restarting HA loses all timers.
- **Keep logging light.** VERBOSE logging on the audio components starves the
  wake-word task and can crash the board.
- Wi-Fi power saving is turned off. Audio streaming needs it.
