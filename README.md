# DTAI-Group-4
# ⚡ VoltGuard: AI-Based Transformer Voltage Monitoring

VoltGuard is an AI-based system that continuously monitors the voltage of a residential society transformer, detects abnormal patterns, and sends early alerts so problems are fixed before they damage equipment or cause power failures.

## Problem

Society transformers can suffer from voltage fluctuations, overvoltage and undervoltage. These faults damage lifts, pumps, motors and electronics, and cause outages. Today they are usually noticed only after they become serious.

## Solution

VoltGuard measures each phase (R, Y, B) in real time, analyzes the readings with rules and an anomaly detection model, and notifies the society manager and electrician the moment something looks wrong.

## Features

- Continuous per-phase voltage monitoring
- Detection of overvoltage, undervoltage, sags and swells, phase imbalance and fluctuation
- Early alerts by SMS, WhatsApp, push notification and email
- Live web dashboard with voltage history and alert log
- Local data buffering when the network drops
- Per-transformer configurable thresholds

## What It Detects

| Condition | Typical trigger |
|---|---|
| Overvoltage | Above about +6% of nominal (about 244 V on a 230 V phase) |
| Undervoltage | Below about −6% (about 216 V) |
| Sag / swell | Short deviation lasting a few cycles to seconds |
| Phase imbalance | Phases differ by more than about 5% |
| Fluctuation / flicker | High short-term variance |

## System Architecture

```
Transformer LT side
   │  voltage sensing (R, Y, B)
   ▼
ESP32 / gateway ──(Wi-Fi or 4G, MQTT)──► Cloud
                                          ├─ Time-series DB (InfluxDB / TimescaleDB)
                                          ├─ AI engine (rules + anomaly detection)
                                          └─ Alert service
                                                 │
                                                 ▼
                                   Dashboard + SMS / WhatsApp / Email
```

**Sensing layer:** PT or voltage divider modules, or an energy-metering IC such as ATM90E36. Optional current, temperature and frequency sensors.
**Communication layer:** MQTT readings every 1 to 5 seconds over Wi-Fi or GSM/4G.
**Cloud and AI layer:** time-series storage, anomaly detection and alerting.
**User layer:** web/mobile dashboard and notifications.

## Tech Stack

| Area | Tools |
|---|---|
| Hardware | ESP32, voltage sensing module / ATM90E36 |
| Protocol | MQTT |
| Database | InfluxDB or TimescaleDB |
| AI / ML | Python, threshold rules, statistical and ML anomaly detection |
| Frontend | HTML, CSS, JavaScript dashboard |
| Alerts | SMS, WhatsApp, email, push |

## Repository Structure

> Update this to match your actual folders.

```
VoltGuard/
├── hardware/        # circuit diagrams, sensor wiring, firmware
├── backend/         # MQTT ingestion, AI engine, alert service
├── website/         # landing page and live demo (voltguard.html)
├── docs/            # report, presentation, diagrams
└── README.md
```

## Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

# 2. Open the website demo
open website/voltguard.html      # or double-click the file

# 3. Backend (add your own steps)
# pip install -r requirements.txt
# python backend/main.py
```

## Live Demo

The website includes a simulated monitor where you can trigger overvoltage, undervoltage, sag, imbalance and fluctuation and watch the system respond.

Demo link: _add your link here_

## Team Members

| # | Name | Role | Google Drive Link |
|---|------|------|-------------------|
| 1 | Aaradhya Sharma | 2026BTech001 | https://drive.google.com/drive/folders/1suqBWluUp6IzqHWHDqU6-d1o_Mqg3Gms |
| 2 | Alankriti Jain | 2026BTech006 | https://drive.google.com/drive/folders/1suqBWluUp6IzqHWHDqU6-d1o_Mqg3Gms |
| 3 | Yashvardhan Singh Rathore | 2026BTech057 | https://drive.google.com/drive/folders/1suqBWluUp6IzqHWHDqU6-d1o_Mqg3Gms |
| 4 | Yashvi Verma | 2026BTech058 | https://drive.google.com/drive/folders/1suqBWluUp6IzqHWHDqU6-d1o_Mqg3Gms |

**Project folder (shared):** _paste Google Drive link here_

## Future Scope

- Predictive maintenance using current and temperature data
- Load forecasting and overload warnings
- Multi-transformer fleet dashboard for utilities and housing federations
- Mobile app with offline alerts

## License

_Add a license (for example MIT) or remove this section._
