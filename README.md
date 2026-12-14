# 🔥 MH2 AI CCTV — Intelligent Fire Emergency System

Real-time **fire & smoke detection** with an **automatic Bangla voice call** to the homeowner.
When a fire is confirmed, the system calls a configured contact and tells them, in Bangla, to leave the house immediately.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![YOLO](https://img.shields.io/badge/Model-YOLO-orange)
![Platform](https://img.shields.io/badge/Platform-Windows-lightgrey)
![Status](https://img.shields.io/badge/Status-Active%20Development-yellow)

> ⚠️ **Safety notice:** This is an experimental project. It is **not** a certified fire alarm and must **not** replace smoke detectors, sprinklers, or a call to your local emergency service (Bangladesh: **999**). Always keep a certified alarm installed.

---

## ✨ Features

- 🎥 **Live camera monitoring** (USB / webcam today, IP-CCTV via RTSP planned)
- 🧠 **YOLO-based fire & smoke detection** with GPU (CUDA) or CPU inference
- 🔥 **Flame colour/flicker analysis** to reduce false alarms (static images, lamps, etc.)
- 🎯 **Multi-frame confirmation** and object tracking before raising an alarm
- 📞 **Automatic WhatsApp voice call** using a browser-based virtual microphone (no VB-Cable needed)
- 🗣️ **Bangla text-to-speech** (Microsoft Edge neural voice) played directly into the call
- ⏱️ Speaks a few seconds after the call starts, plays the message once, then hangs up
- 🖥️ Modern dark **dashboard** (CustomTkinter) with live video, confidence gauges and event history
- 🔁 Automatic retries, cooldown between calls, manual reset / test-call buttons
- 📝 Event logging to `events.log`

## 🧩 How it works

```mermaid
flowchart LR
    A[Camera / CCTV] --> B[YOLO + Flame Analysis]
    B --> C{Confirmed?}
    C -- No --> A
    C -- Yes --> D[WhatsApp Web Call]
    D --> E[Bangla voice message]
    E --> F[Hang up + cooldown]
```

## 📦 Requirements

- Windows 10/11
- Python 3.10+
- Google Chrome
- A webcam / USB camera
- A trained fire & smoke YOLO model at `models/fire_smoke.pt`
- A WhatsApp account (scan the QR code once on first run)
- Internet connection (for WhatsApp and Bangla TTS)

## 🚀 Installation

```bash
git clone https://github.com/<your-username>/mh2-ai-cctv.git
cd mh2-ai-cctv

python -m venv venv
venv\Scripts\activate

pip install customtkinter opencv-python numpy torch pillow ultralytics edge-tts playwright
playwright install
```

Place your model file here:

```
models/fire_smoke.pt
```

## ▶️ Usage

```bash
python main.py
```

1. On first run, scan the WhatsApp QR code in the Chrome window that opens.
2. Press **TEST CALL** to verify the call and voice work.
3. Leave the app running. It monitors the camera and calls automatically on a confirmed fire.

| Button | Action |
|---|---|
| **TEST CALL** | Starts a test emergency call |
| **RESET / STOP CALL** | Cancels the current incident and pauses auto-calling for 60 s |

## ⚙️ Configuration

Main settings are at the top of `main.py`:

| Setting | Description |
|---|---|
| `CONTACT_LOCAL` | Phone number to call |
| `ANNOUNCEMENT` | Bangla message spoken in the call |
| `SPEAK_AFTER_CALL` | Seconds after dialling before speaking |
| `FIRE_CONFIDENCE` / `SMOKE_CONFIDENCE` | Detection thresholds |
| `CONFIRM_FRAMES` | Frames needed to confirm (raise to reduce false alarms) |
| `REPEAT_CALL_SECONDS` | Cooldown before calling again |
| `CALL_ATTEMPTS` | Retries if a call fails |

> 🔒 Never commit your real phone number, camera passwords, or the `wa_profile/` folder (it contains your WhatsApp session).

## 🗂️ Project structure

```
mh2-ai-cctv/
├── main.py
├── models/
│   └── fire_smoke.pt
├── wa_profile/        # WhatsApp session (git-ignored)
├── events.log         # runtime log (git-ignored)
└── README.md
```

## 🛣️ Roadmap

**Camera / CCTV**
- [ ] RTSP / IP-camera support (Hikvision, Dahua, CP Plus, ONVIF)
- [ ] Multiple cameras with per-camera location in the voice message
- [ ] Ignore zones (stove, lamps, TV) and day/night profiles
- [ ] Auto-reconnect and low-latency stream handling

**Alerts**
- [ ] GSM module (SIM800 / SIM900 / SIM7600) for **real cellular voice calls and SMS**
- [ ] Automatic SMS fallback with a snapshot when the call fails
- [ ] Telegram bot alerts with photo / short video clip
- [ ] Multiple contacts with call escalation
- [ ] Optional call to the fire service through a supported telephony gateway

**Sensors & hardware**
- [ ] ESP32 / Arduino with flame, MQ-2 smoke/gas and temperature sensors
- [ ] Local buzzer / siren and relay to cut gas or power
- [ ] Sensor + camera fusion to cut false alarms

**Reliability**
- [ ] Settings screen / `config.json` instead of editing code
- [ ] Offline pre-recorded voice (no internet needed for TTS)
- [ ] Auto-start with Windows, watchdog, daily health-check message
- [ ] Incident photo / clip recording
- [ ] Better model: larger dataset, night / IR fire samples

**Platform**
- [ ] Linux and Raspberry Pi / Jetson support
- [ ] Web dashboard and mobile app

## 🤝 Contributing

Issues and pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

## 📄 License

Released under the MIT License. See `LICENSE` for details.

## ⚠️ Disclaimer

The authors are not responsible for any damage, injury, or loss resulting from the use or failure of this software. Use it only as an additional layer of protection.
