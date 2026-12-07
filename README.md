<div align="center">

# 🦷 Bright Smile AI Receptionist

**A voice-based AI receptionist for dental clinics: answers calls, books real appointments, escalates emergencies and logs every call automatically.**

Built with **Retell AI** (voice agent) + **n8n** (automation) + **Google Calendar, Sheets and Gmail**.

![n8n](https://img.shields.io/badge/n8n-workflows-EA4B71?logo=n8n&logoColor=white)
![Retell AI](https://img.shields.io/badge/Retell_AI-voice_agent-6C47FF)
![Google Calendar](https://img.shields.io/badge/Google_Calendar-booking-4285F4?logo=googlecalendar&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-call_log-34A853?logo=googlesheets&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-alerts-EA4335?logo=gmail&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)
![Status](https://img.shields.io/badge/status-demo--ready-brightgreen)

[Overview](#-overview) · [Demo](#-demo) · [Features](#-features) · [Architecture](#-architecture) · [Quick Start](#-quick-start) · [Docs](#-documentation) · [Contact](#-contact)

</div>

---

## 📖 Overview

Dental clinics lose patients every day to missed calls, long hold times and after-hours voicemail. **Bright Smile AI Receptionist** is an end-to-end AI phone system that handles the whole call: it talks to the patient naturally, finds a free slot in the clinic's real calendar, books it, alerts staff about dental emergencies, and records every call in a spreadsheet with an email summary.

The project is a set of **four production-style n8n workflows** that act as the "tools" behind a Retell AI voice agent. The AI handles the conversation; n8n handles everything that must be **accurate and safe** (calendar checks, bookings, alerts and logging).

> **Core principle:** the AI never guesses. It only offers times that exist in Google Calendar and only says "booked" after Google Calendar returns an event ID.

---

## 🎬 Demo

> 📌 *Add your demo assets here after uploading them to `assets/demo/`.*

| | |
|---|---|
| 🎥 **Video demo** | `[Watch the demo](assets/demo/demo.mp4)` *(or paste your YouTube / Loom link)* |
| 📞 **Sample call recording** | `[Listen](assets/demo/sample-call.mp3)` |

![Architecture overview](assets/screenshots/architecture-overview.png)

---

## ✨ Features

| Capability | What it does |
|---|---|
| 📅 **Live availability** | Reads the real Google Calendar, respects opening hours, working days, service length, buffers and a minimum lead time, then offers up to 3 genuine slots. |
| ✅ **Safe booking** | Books only after an explicit caller "yes", validates name, phone (E.164), service, date and slot, and re-checks the calendar right before creating the event. |
| 🔁 **Duplicate protection** | Each call ID can create only one appointment. Repeat requests return the existing booking instead of double booking. |
| 🚨 **Emergency escalation** | Severe pain, swelling, bleeding, trauma or breathing trouble trigger an immediate email alert to staff. Emergencies are never blocked by validation. |
| 📞 **Staff callback requests** | Anything the AI cannot handle becomes a callback request emailed to the clinic. |
| 📊 **Automatic call log** | One row per call in Google Sheets with reason, service, booking status, emergency flag, transfer status, outcome and summary. |
| ✉️ **Call summary email** | A short plain-text summary is emailed to the clinic once per call. |
| 🔐 **Security built in** | Header-auth on every tool webhook, HMAC-SHA256 signature check on the post-call webhook, no transcripts stored, no health details in calendar titles. |
| 🛡️ **Fail-safe design** | If Calendar, Gmail or Sheets fail, the agent is told clearly (never to guess) and an admin alert is emailed. |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    P([📱 Patient calls]) --> R[Retell AI<br/>Voice Agent]

    R -- check_availability --> W1[n8n 1<br/>Check Availability]
    R -- book_appointment --> W2[n8n 2<br/>Book Appointment]
    R -- send_emergency_alert<br/>request_staff_callback --> W3[n8n 3<br/>Emergency & Callback]
    R -- post-call webhook --> W4[n8n 4<br/>Call Logging & Summary]

    W1 <--> GC[(Google Calendar)]
    W2 <--> GC
    W3 --> GM[Gmail<br/>Staff inbox]
    W4 --> GS[(Google Sheets<br/>Call log)]
    W4 --> GM
    W4 -. verifies bookings .-> GC
```

### The four workflows

| # | Workflow | Triggered by | Endpoint | Services |
|---|---|---|---|---|
| 1 | [Check Availability](workflows/01_Bright_Smile_Check_Availability.json) | Retell function `check_availability` | `POST /webhook/bright-smile/check-availability` | Google Calendar |
| 2 | [Book Appointment](workflows/02_Bright_Smile_Book_Appointment.json) | Retell function `book_appointment` | `POST /webhook/bright-smile/book-appointment` | Google Calendar |
| 3 | [Emergency Alert and Staff Callback](workflows/03_Bright_Smile_Emergency_Alert_and_Callback.json) | Retell functions `send_emergency_alert`, `request_staff_callback` | `POST /webhook/bright-smile/emergency-alert`<br>`POST /webhook/bright-smile/staff-callback` | Gmail |
| 4 | [Call Logging and Summary (v2)](workflows/04_Bright_Smile_Call_Logging_and_Summary_v2.json) | Retell post-call webhook | `POST /webhook/bright-smile/retell-post-call` | Google Sheets, Gmail, Google Calendar |

📐 Full details: [docs/architecture.md](docs/architecture.md)

---

## 🖼️ Screenshots

> 📌 *Upload your images to `assets/screenshots/` using the file names suggested in [assets/screenshots/README.md](assets/screenshots/README.md).*

| Workflow 1: Check Availability | Workflow 2: Book Appointment |
|---|---|
| ![Workflow 1](assets/screenshots/workflow-1-check-availability.png) | ![Workflow 2](assets/screenshots/workflow-2-book-appointment.png) |

| Workflow 3: Emergency & Callback | Workflow 4: Call Logging |
|---|---|
| ![Workflow 3](assets/screenshots/workflow-3-emergency-alert.png) | ![Workflow 4](assets/screenshots/workflow-4-call-logging.png) |

| Booked appointment | Call log sheet |
|---|---|
| ![Calendar](assets/screenshots/google-calendar-booking.png) | ![Sheet](assets/screenshots/call-log-sheet.png) |

| Call summary email | Emergency alert email |
|---|---|
| ![Summary](assets/screenshots/summary-email.png) | ![Emergency](assets/screenshots/emergency-email.png) |

---

## 🧰 Tech Stack

| Layer | Tool |
|---|---|
| Voice AI agent | [Retell AI](https://www.retellai.com/) |
| Automation / backend | [n8n](https://n8n.io/) (cloud or self-hosted) |
| Scheduling | Google Calendar API (OAuth2) |
| Call database | Google Sheets API (OAuth2) |
| Notifications | Gmail API (OAuth2) |
| Logic | JavaScript (n8n Code nodes, Luxon date handling) |

---

## 🚀 Quick Start

### Prerequisites
- An **n8n** instance (cloud or self-hosted, with public HTTPS URL)
- A **Retell AI** account and a voice agent
- A **Google account** with Calendar, Sheets and Gmail access
- Basic familiarity with importing workflows in n8n

### Setup in 7 steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/bright-smile-ai-receptionist.git
   cd bright-smile-ai-receptionist
   ```
2. **Import the four workflows** from [`workflows/`](workflows/) into n8n (*Workflows → Import from File*).
3. **Create credentials in n8n**
   - *Header Auth* named `x-nevora-key` with your own long random secret
   - Google Calendar OAuth2, Google Sheets OAuth2, Gmail OAuth2
4. **Create the call-log sheet** by importing [`templates/call-log-sheet-template.csv`](templates/call-log-sheet-template.csv) into Google Sheets. Name the tab `Bright Smile Call Logs`.
5. **Fill in each workflow's yellow `Configuration` node** (calendar ID, working days, service durations, booking horizon, alert emails, sheet ID, Retell API key). Keep Workflows 1 and 2 identical.
6. **Activate the workflows** and copy each **Production URL** (it contains `/webhook/`, not `/webhook-test/`).
7. **Configure Retell**: add the four custom functions, set the header `x-nevora-key`, add post-call analysis fields and point the agent's webhook URL to Workflow 4.

📘 Step-by-step with screenshots: [docs/setup-guide.md](docs/setup-guide.md)
🎙️ Retell functions and fields: [docs/retell-configuration.md](docs/retell-configuration.md)

### Minimum configuration values

| Setting | Example |
|---|---|
| `CLINIC_TIMEZONE` | `America/New_York` |
| `OPEN_TIME` / `CLOSE_TIME` | `09:00` / `20:00` |
| `WORKING_DAYS` | `Mon,Tue,Wed,Thu,Fri,Sat` |
| `BOOKING_HORIZON_DAYS` | `30` |
| `SERVICE_DURATION_MINUTES` | `{"general_checkup": 30, "teeth_cleaning": 45, ...}` |
| `GOOGLE_CALENDAR_ID` | `your-clinic@gmail.com` |

> Until required values are set to something other than `CONFIGURE`, the workflows **safely refuse** and the agent offers a staff callback instead of guessing.

---

## 📂 Repository Structure

```
bright-smile-ai-receptionist/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
├── .gitignore
├── workflows/                       # n8n workflow exports (import these)
│   ├── 01_Bright_Smile_Check_Availability.json
│   ├── 02_Bright_Smile_Book_Appointment.json
│   ├── 03_Bright_Smile_Emergency_Alert_and_Callback.json
│   └── 04_Bright_Smile_Call_Logging_and_Summary_v2.json
├── docs/                            # Detailed documentation
│   ├── architecture.md
│   ├── setup-guide.md
│   ├── retell-configuration.md
│   ├── configuration.md
│   ├── api-reference.md
│   ├── security-and-privacy.md
│   ├── testing.md
│   └── troubleshooting.md
├── examples/
│   ├── requests/                    # Sample Retell → n8n payloads
│   └── responses/                   # Sample n8n → Retell responses
├── templates/
│   └── call-log-sheet-template.csv  # Google Sheet column headers
├── assets/
│   ├── screenshots/                 # Add your screenshots here
│   ├── demo/                        # Add demo video / audio here
│   └── diagrams/                    # Optional exported diagrams
└── .github/
    └── ISSUE_TEMPLATE/bug_report.md
```

---

## 📚 Documentation

| Document | Description |
|---|---|
| [Architecture](docs/architecture.md) | How the pieces fit together, with flow diagrams per workflow |
| [Setup Guide](docs/setup-guide.md) | Complete installation and go-live steps |
| [Retell Configuration](docs/retell-configuration.md) | Functions, parameters, headers and post-call analysis fields |
| [Configuration Reference](docs/configuration.md) | Every setting in every `Configuration` node |
| [API Reference](docs/api-reference.md) | Request and response formats, error codes |
| [Security & Privacy](docs/security-and-privacy.md) | Authentication, signatures, data minimisation |
| [Testing](docs/testing.md) | How to test each workflow with curl and test calls |
| [Troubleshooting](docs/troubleshooting.md) | Common problems and fixes |

---

## 🔐 Security Highlights

- Tool webhooks require the `x-nevora-key` header (Header Auth).
- The post-call webhook verifies Retell's `X-Retell-Signature` (HMAC-SHA256, 5-minute window); anything unverified gets `401` and is dropped.
- Booking identity comes from Retell's `call` object, never from what the AI says.
- No transcripts are stored; calendar titles never contain health details.
- Workflow exports contain placeholders only (`CONFIGURE`, `REPLACE_ME`).

See [docs/security-and-privacy.md](docs/security-and-privacy.md) for details.

---

## ⚠️ Known Limitations

- **Race window:** if two *different* calls pick the same slot in the same second, both could pass the final re-check. For heavy production use, add a calendar lock or booking queue.
- **Emergency alerts are email-only**, so staff may not see them instantly. The agent is instructed not to promise a callback time. Consider adding SMS or phone paging for production.
- **Demo-grade compliance:** review HIPAA / local privacy rules before handling real patient data.

---

## 🗺️ Roadmap

- [ ] SMS / WhatsApp confirmation to patients
- [ ] Reschedule and cancel appointment workflows
- [ ] SMS or phone-call paging for emergency alerts
- [ ] Multi-dentist / multi-room calendars
- [ ] Dashboard for call analytics
- [ ] Booking lock to remove the same-second race window

---

## 🤝 Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first, and open an issue for bugs or ideas.

## 📄 License

Released under the [MIT License](LICENSE).

## 👤 Contact

**Areel Arshad** · Founder, **Nevora Labs** (AI automation agency)

- 🌐 Website: [nevoraalabs.com](https://nevoraalabs.com)
- 💼 LinkedIn: `<add your link>`
- 📧 Email: `<add your email>`
- 🐙 GitHub: [`@<your-username>`](https://github.com/<your-username>)

---

<div align="center">

⭐ If this project helps you, please give it a star.

*Built with ❤️ by Nevora Labs*

</div>
