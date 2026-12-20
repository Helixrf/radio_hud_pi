# HelixRF HUD for Raspberry Pi

A large heads-up display for Icom radios on your own **Raspberry Pi** and any **HDMI
monitor or TV**. It shows your radio's frequency, mode, meters and a live
spectrum/waterfall scope, lets you tune and switch bands and modes with the mouse,
decodes digital modes, and mirrors everything to a web browser on your network.

*Designed by Fazlay Rabby (S21RC).*

> This repository distributes the **SD card image and the update files** for the
> HelixRF HUD for Raspberry Pi. Download them from the [**Releases**](../../releases/latest) page.
>
> 📖 **User manual with step-by-step instructions:**
> [docs.helixrf.com/helixrf-hud-raspberry-pi](https://docs.helixrf.com/helixrf-hud-raspberry-pi/latest/)
> · [Getting started](https://docs.helixrf.com/helixrf-hud-raspberry-pi/latest/getting-started/)
> · [Setup](https://docs.helixrf.com/helixrf-hud-raspberry-pi/latest/setup/)
> · [Using the HUD](https://docs.helixrf.com/helixrf-hud-raspberry-pi/latest/using/)
> · [Updates](https://docs.helixrf.com/helixrf-hud-raspberry-pi/latest/firmware/)
>
> 🛒 **Licence:** [HelixRF External USB Radio Display App for Raspberry Pi](https://helixrf.com/product/helixrf-hud-raspberry-pi/)

Looking for the version for ready-made ESP32-P4 touch displays? See
[Helixrf/radio_hud](https://github.com/Helixrf/radio_hud).

> [!TIP]
> **WSJT-X on your Windows PC?** The free [HelixRF Link](https://github.com/Helixrf/helixrf-link)
> program connects WSJT-X to the HUD over your network: audio, frequency and PTT.
> [How to use it](https://docs.helixrf.com/helixrf-hud-raspberry-pi/latest/helixrf-link/)

---

## Hardware

| | |
|---|---|
| **Computer** | Raspberry Pi 4 (2 GB or more) or Raspberry Pi 5, with its official power supply |
| **Storage** | microSD card, 16 GB or more |
| **Screen** | Any HDMI monitor or TV (layouts for 1024 × 600, 1280 × 800 and 1920 × 1080; other sizes are scaled), micro-HDMI to HDMI cable |
| **Input** | USB mouse (on-screen keyboard; a USB touch screen also works) |
| **Radio** | A compatible radio connected over USB. Please check the compatible radios in the [product description](https://helixrf.com/product/helixrf-hud-raspberry-pi/). |
| **Network** | WiFi (2.4 or 5 GHz) or a network cable |

## Files

Each release has these files under **Assets**:

| File | What it is |
|---|---|
| `helixrf-hud-v<version>-RaspberryPi.img.xz` | The SD card image, for a new installation. |
| `helixrf-hud-v<version>-RaspberryPi.hudpkg` | The update, for a HUD that is already running. |
| `SHA256SUMS.txt` | Checksums, to check the download (optional). |
| `LICENSE.txt`, `THIRD_PARTY_NOTICES.txt` | Licence terms (EULA) and open-source notices. |

## Install

1. Download `helixrf-hud-v<version>-RaspberryPi.img.xz`.
2. Write it to the microSD card with [Raspberry Pi Imager](https://www.raspberrypi.com/software/):
   **Operating system → Use custom**, and answer **No** to OS customisation.
3. Put the card in the Raspberry Pi, connect the monitor to **HDMI 0**, the mouse and the
   radio to USB, then the power.
4. Set up WiFi on the screen or with your phone (**Settings → WiFi**), or plug in a
   network cable.

Step by step, with pictures: [Getting started](https://docs.helixrf.com/helixrf-hud-raspberry-pi/latest/getting-started/).

## Update

1. Open **http://helixrf-hud.local/update** on a device on the same network.
2. Upload `helixrf-hud-v<version>-RaspberryPi.hudpkg` from the latest release.

Settings and licence are kept. Every update is signed by HelixRF; the HUD refuses other
files. If a new version does not run for 60 seconds, the HUD goes back to the version
before by itself. More: [Updates](https://docs.helixrf.com/helixrf-hud-raspberry-pi/latest/firmware/).

## Features

**Free**
- HUD display: frequency, mode, filter, split/tune state, S / Po / SWR / ALC and voltage/current meters
- Live spectrum + waterfall scope with click-to-tune
- Band, mode and function (PRE/ATT/AGC/NB/NR, SPLIT, TUNE, A/B) control
- DX cluster with call / mode / band filters; grayline map with the latest spots
- Propagation map (experimental): one map after each power-on, a new map every hour with a
  licence or during the trial
- Demo radio: every screen with simulated signals, no radio needed

**Premium (activation code)**
- Decoders: CW, FT8, FT4, RTTY
- Web live display (HUD mirror in the browser)
- Network radio server: use WSJT-X on your PC with [HelixRF Link](https://github.com/Helixrf/helixrf-link),
  or connect wfview as if the radio were on the LAN

Unlicensed HUDs get a short preview of the premium features after each power-on. A
14-day free trial is built in (**Settings → Licence**).

## Licensing / activation

The activation code is made for the **Device ID** of your Raspberry Pi (**Settings →
Licence**, form `XXXXX-XXXXX`). It belongs to that Raspberry Pi, not the SD card: on a new
card, enter the same code again. Codes for the ESP32-P4 displays do not work on a Raspberry
Pi, and the other way round.
Details: [Activate your licence](https://docs.helixrf.com/helixrf-hud-raspberry-pi/latest/getting-started/#5-activate-your-licence).

## License

The HelixRF HUD programs are proprietary. See [LICENSE](LICENSE) (End User License
Agreement): downloading or using them means you accept it. The SD card image also
contains a Linux operating system based on Raspberry Pi OS and Debian, whose programs
stay under their own open-source licences (GPL, LGPL and others); the EULA does not
restrict them. See [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

## Safety and trademarks

The software can command a connected radio to **transmit**. You are responsible for
operating within your amateur-radio license and local regulations.

Raspberry Pi is a trademark of Raspberry Pi Ltd. Icom, Yaesu and Kenwood are trademarks of
their respective owners. HelixRF is an independent product and is **not** affiliated with,
endorsed or sponsored by them.
