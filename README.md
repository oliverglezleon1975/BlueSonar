# 🌊 BlueSonar

🇬🇧 English · 🇪🇸 [Español](README.es.md)

## Intelligent underwater acoustic monitoring system for port environments

> **Listen to protect.**
>
> BlueSonar turns underwater noise, invisible to most of us, into data that ports can measure, analyse and use to make better decisions.

---

<p align="center">
  <strong>MEASURE · UNDERSTAND · MANAGE · REDUCE</strong>
</p>

---

## 🎯 The problem

Ports monitor more and more variables: water quality, air quality, weather, maritime traffic, energy consumption...

However, there is one environmental variable that remains largely invisible:

### 🔊 Underwater noise

Engines, propellers, manoeuvres, dredging and other port activities generate noise under water.

This noise can affect the behaviour and welfare of marine wildlife, especially in confined environments such as marinas and fishing ports.

The problem is simple:

> **We cannot reduce what we do not measure.**

BlueSonar was created to provide that measurement capability.

---

# 💡 The solution

BlueSonar is an IoT underwater acoustic monitoring system designed specifically for port environments.

The system combines:

- 🎙️ Underwater hydrophones
- ⚡ Electronics and signal acquisition
- 🧠 Digital signal processing
- 📡 IoT connectivity
- 🗄️ Data storage
- 📊 Monitoring dashboard
- 🤖 Intelligent event analysis
- 🌐 Modular, scalable architecture

### Conceptual architecture

```text
        🌊 UNDERWATER ENVIRONMENT
                 │
                 ▼
          🎙️ HYDROPHONE
                 │
                 ▼
       ⚡ SIGNAL ACQUISITION
                 │
                 ▼
       🧠 DIGITAL PROCESSING
                 │
                 ▼
             📡 IoT
                 │
        ┌────────┴────────┐
        ▼                 ▼
   🗄️ DATABASE         📊 DASHBOARD
        │                 │
        └────────┬────────┘
                 ▼
       🔎 EVENT ANALYSIS
                 │
                 ▼
        🚦 ALERTS / INDICATORS
                 │
                 ▼
       🌱 ENVIRONMENTAL MANAGEMENT
```

---

# 🔧 Hardware

The project is at the proof-of-concept stage (TRL 1–3). The table below lists what is known today. Items marked **TBD** have not been selected yet.

### Available now

| Item | Status | Notes |
|---|---|---|
| Raspberry Pi 5 (×1) | ✅ Available | Main computer for acquisition and processing. RAM size not yet recorded. Currently running QNX; to be reflashed with Raspberry Pi OS Lite (64-bit), see below. |
| HiFiBerry Studio ADC XLR | ✅ Available | Audio ADC HAT for the Pi. 2 fully balanced inputs (XLR / 6.35 mm jack combo), 24-bit, 44.1–192 kHz, gain −12 to +32 dB, SNR 110 dB (typ.). Max input 4.2 Vrms balanced. **No phantom power**, so a hydrophone that needs supply power will need an external source. |
| HiFiBerry Steel Case for XLR (Pi 5) | ✅ Available | Metal case for the Pi 5 + Studio ADC XLR; protects the board from XLR plugging stress. Not waterproof: it must sit in a sealed enclosure above the water. |
| Arduino development boards | ✅ Available | Models and quantities not yet recorded. These will only be used if a specific need comes up (e.g. auxiliary sensors, watchdog, power control). |
| 3D printer | ✅ Available | For prototype enclosures, mounts and mechanical parts. |
| Basic lab equipment | ✅ Available | Bench power supplies and measurement equipment. |

### Still to be selected

| Item | Status |
|---|---|
| Hydrophone | TBD (largest expected share of the ~€3,000 materials budget). Must match the Studio ADC XLR input: balanced output preferred, and its own power if it is preamplified. |
| Hydrophone preamplifier / power | TBD, depending on the hydrophone chosen |
| Storage | TBD |
| Power supply (mains or autonomous) | TBD, to be assessed at the pilot site |
| Outdoor enclosure and mounting (marine-grade) | TBD |

---

# 🍓 Raspberry Pi OS setup

Short guide to preparing the Raspberry Pi 5 with **Raspberry Pi OS Lite (64-bit)**. Use a **new microSD card** so the existing QNX card stays intact.

1. **Flash the card.** Install [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on your computer. Choose *Raspberry Pi 5* → *Raspberry Pi OS (other)* → *Raspberry Pi OS Lite (64-bit)*, then select the microSD card.
2. **Preset the configuration** in Imager's customisation step:
   - Hostname: e.g. `bluesonar-01`
   - Username and a strong password
   - Wi-Fi network and country (skip if using Ethernet)
   - Time zone: `Atlantic/Canary`, keyboard layout as needed
   - Enable SSH (public-key authentication recommended)
3. **First boot.** Insert the card, power the Pi with the official 27 W USB-C supply and wait a couple of minutes. Connect from your computer:
   ```bash
   ssh <user>@bluesonar-01.local
   ```
4. **Update the system:**
   ```bash
   sudo apt update && sudo apt full-upgrade -y
   sudo reboot
   ```
5. **Check the time zone and clock:**
   ```bash
   timedatectl
   # if needed:
   sudo timedatectl set-timezone Atlantic/Canary
   ```
   Accurate time matters because every acoustic recording is timestamped.
6. **Enable the HiFiBerry Studio ADC XLR.** The board has a HAT EEPROM and is usually detected automatically. If it does not appear, add this line to `/boot/firmware/config.txt` and reboot:
   ```text
   dtoverlay=hifiberry-adc
   ```
   Then check that it is listed as a capture device:
   ```bash
   arecord -l
   ```
7. **Optional:** run `sudo raspi-config` to review localisation and interface options.

See the official [Raspberry Pi Imager documentation](https://www.raspberrypi.com/documentation/computers/imager.html) for details.
