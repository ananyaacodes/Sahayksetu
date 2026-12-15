<div align="center">

<img src="assets/banner.svg" alt="SahayakSetu - report civic problems in your own language. AI routes it, humans verify it, you track it." width="100%"/>

<br/>

![Event](https://img.shields.io/badge/Code%20Relay-5.0%20%C2%B7%20IIT%20Bhubaneswar-0F766E?style=for-the-badge)
![Track](https://img.shields.io/badge/Track-AI%20for%20Bharat-1D4ED8?style=for-the-badge)
![Sub-track](https://img.shields.io/badge/Sub--track-Governance%20%26%20Public%20Services-B45309?style=for-the-badge)

![React](https://img.shields.io/badge/React-Vite-61DAFB?style=flat-square&logo=react&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-Python-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Gemini](https://img.shields.io/badge/Google%20Gemini-free%20tier-4285F4?style=flat-square&logo=googlegemini&logoColor=white)
![Languages](https://img.shields.io/badge/Languages-English%20%C2%B7%20%E0%A4%B9%E0%A4%BF%E0%A4%A8%E0%A5%8D%E0%A4%A6%E0%A5%80%20%C2%B7%20%E0%AC%93%E0%AC%A1%E0%AC%BC%E0%AC%BF%E0%AC%86-0F766E?style=flat-square)
![Data](https://img.shields.io/badge/Data-synthetic%20only-success?style=flat-square)

**[Live demo](https://ananyaacodes.github.io/sahayaksetu/)** &nbsp;·&nbsp; **[Demo video](#demo)** &nbsp;·&nbsp; **[API docs](#api)** &nbsp;·&nbsp; **[Run locally](#run-it-locally)**

*अपनी भाषा में शिकायत करें &nbsp;·&nbsp; ନିଜ ଭାଷାରେ ଅଭିଯୋଗ କରନ୍ତୁ &nbsp;·&nbsp; Report in your own language*

</div>

<img src="assets/divider.svg" width="100%" alt=""/>

## The problem

Filing a civic complaint in India still means finding the right office, filling an English form and hoping it reaches the right desk. Then there is no status and no record of who acted. For someone on a basic phone, with a weak network, who reads only Odia or Hindi, it is easier to give up. The pothole, the dry tap and the uncollected garbage stay.

**SahayakSetu** (*sahayak* = helper, *setu* = bridge) is the bridge between that citizen and the department that can fix the problem.

> **The last user in the line:** a resident of an Odisha ward on a basic phone, with low literacy and a weak network, who depends on a middleman or a helper at the CSC to file anything.

## What it does

Instead of answering a question, the AI carries a complaint through a complete workflow:

```mermaid
flowchart LR
    A([Citizen speaks or types<br/>in Odia / Hindi / English]) --> B[Consent screen<br/>what is collected and why]
    B --> C[Personal details redacted<br/>before AI sees the text]
    C --> D{Gemini available?}
    D -- yes --> E[Gemini summarises,<br/>classifies, suggests department]
    D -- no --> F[Rule-based fallback<br/>does the same]
    E --> G{Confident?}
    F --> G
    G -- "yes (0.6 or more)" --> H[Citizen reviews<br/>and confirms]
    G -- "no, or 2 departments" --> I[Triage officer<br/>assigns by hand]
    I --> H
    H --> J[Ticket ID +<br/>private tracking token]
    J --> K[Officer updates status<br/>and adds remarks]
    K --> L([Citizen tracks status history<br/>until resolved])

    style A fill:#0F766E,color:#fff,stroke:#0F766E
    style L fill:#15803D,color:#fff,stroke:#15803D
    style I fill:#BE123C,color:#fff,stroke:#BE123C
    style F fill:#B45309,color:#fff,stroke:#B45309
```

| Step | Citizen sees | Officer sees |
|---|---|---|
| 1. Describe | Consent screen, then a simple form in their language | n/a |
| 2. Analyse | AI summary, category and suggested department, with a label saying **Gemini** or **Fallback** | n/a |
| 3. Verify | Edit and confirm the summary | n/a |
| 4. Route | Ticket ID and tracking token | Complaint in the right department queue, or in **Triage** if the AI was unsure |
| 5. Resolve | Status timeline with remarks | Status updates, remarks and a full history |

## Why it is different

- **It never pretends.** Every complaint is labelled `gemini` or `fallback`. If the AI is down, the rule-based classifier keeps the service running.
- **The AI never decides alone.** Low confidence (below 0.6) or two possible departments means a human triage officer decides. The citizen confirms before anything is submitted.
- **Privacy first.** Consent comes before the form. Phone numbers, Aadhaar-like numbers and emails are removed from the text before it goes to the AI.
- **Built for the last user.** Three languages, assisted mode for CSC operators and ward members, and offline drafts for weak networks.
- **Accountable.** Every status change is logged, and the citizen can see the history.

## Design pillars

The track asks for at least four pillars, each tied to a place in the journey. Privacy & Consent is compulsory.

| Pillar | Where it applies | Why the solution fails without it |
|---|---|---|
| **Privacy & Consent** | Before the form and before submit. Only needed fields are collected, anonymous filing is allowed, PII is redacted before the AI call, officers see contact details only on assigned complaints, and the citizen can withdraw and delete. | Citizens will not share details with a system they do not trust, and personal data can be misused. |
| **Inclusive Access** | First step: English, Hindi and Odia UI, plus assisted mode where a CSC operator or ward member files for the citizen. | Low-literacy and non-English users are shut out at step one. |
| **Low-bandwidth & Offline** | While filling the form: light pages with system fonts, drafts saved in the browser and sent when the network returns. | A weak network loses the complaint, and the citizen has to start over. |
| **Auditability & Human Oversight** | Routing and officer actions: a triage officer decides uncertain cases, the citizen sees the status history, and every action is logged with how it was classified. | A wrong AI decision goes unnoticed, and nobody can say who did what. |

## Failure drill

| What goes wrong | What the system does | How a human finds out |
|---|---|---|
| **AI is unavailable** (API down, quota hit, bad key) | The rule-based classifier takes over, and the complaint is marked `fallback`. The citizen still gets a ticket. | The officer dashboard shows a **Fallback** badge. |
| **AI is unsure** (confidence below 0.6, or two departments fit) | The complaint is **not** auto-routed. It goes to the Triage queue, and a human assigns the department. | The Triage queue, with status `Needs Triage`. |
| **Network drops while filing** | The draft stays on the device and shows "saved offline". It is sent automatically when the connection is back. | The citizen sees the offline indicator, and the ticket appears once synced. |

## Architecture

<img src="assets/architecture.svg" alt="SahayakSetu architecture: React citizen portal, FastAPI backend, PII redaction, Gemini or rule-based fallback, router with triage, SQLite, officer dashboard" width="100%"/>

- **Frontend and backend are deployed separately.** GitHub Pages serves only static files, so the FastAPI backend runs on a Python host.
- **Secrets stay on the backend.** `GEMINI_API_KEY` is read from an environment variable and never sent to the browser or committed.
- **No real government systems are connected.** All data is synthetic.

### Tech stack

| Layer | Choice | Why |
|---|---|---|
| Citizen portal and officer dashboard | React + Vite, HashRouter | Fast, works as static files on GitHub Pages |
| Backend | Python + FastAPI | Quick to build, automatic API docs |
| Database | SQLite | Zero setup, enough for the demo |
| AI | Google Gemini (free tier) | No cost, good with Indian languages |
| AI fallback | Python rule-based classifier | The service keeps working when AI is unavailable |
| Offline drafts | Browser `localStorage` | Works with no extra infrastructure |
| Hosting | GitHub Pages (frontend) + Render (backend) | Free |

## Privacy and data

| Data | Why it is collected | Who can see it |
|---|---|---|
| Complaint text | To understand the problem | The assigned department. Phone, Aadhaar-like numbers and emails are redacted before it reaches the AI. |
| District and area | To route to the right ward and department | The assigned department |
| Name and phone (optional) | To contact the citizen. Skipped for anonymous complaints. | Only the officer the complaint is assigned to |
| Helper name (assisted mode) | To record who filed on the citizen's behalf | The assigned officer, in the audit trail |

The citizen can **withdraw consent and delete their data** at any time using the ticket ID and tracking token. An anonymised audit entry remains.

## Run it locally

You need **Python 3.10+** and **Node.js 18+**.

**1. Backend**

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # Windows: copy .env.example .env
uvicorn app.main:app --reload --port 8000
```

Open http://localhost:8000/docs. The app works without a Gemini key, using the rule-based fallback.

**2. Frontend**

```bash
cd frontend
npm install
cp .env.example .env        # Windows: copy .env.example .env
npm run dev
```

Open http://localhost:5173.

### Environment variables

| Where | Variable | Purpose |
|---|---|---|
| `backend/.env` | `GEMINI_API_KEY` | Optional. Without it the fallback classifier is used. |
| `backend/.env` | `ALLOWED_ORIGINS` | Frontend URLs allowed to call the API |
| `frontend/.env` | `VITE_API_URL` | Public URL of the backend. Never put secrets here. |

> **Never commit `.env`.** It is in `.gitignore`.

## API

Interactive docs are at `/docs` when the backend is running.

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | Backend status and whether AI or fallback mode is active |
| `POST` | `/classify` | Analyse a complaint and return summary, category, department, confidence |
| `POST` | `/complaints` | Submit a confirmed complaint with consent, and get a ticket ID and token |
| `POST` | `/complaints/{ticket_id}/track` | Status and history, with ticket ID and tracking token |
| `DELETE` | `/complaints/{ticket_id}` | Withdraw consent and delete personal data |
| `GET` | `/officer/complaints` | Officer queues, including Triage |
| `PATCH` | `/officer/complaints/{id}` | Change status or department and add remarks |

## Demo

> 📹 **Demo video (3 minutes):** *add link here.* It shows one full journey and one failure path (AI unavailable, so the fallback takes over).

## Build status

Update this table as you test each part.

| Part | Status |
|---|---|
| Project setup, FastAPI + React | 🚧 |
| Citizen portal (consent, form, review, ticket) | 🚧 |
| Gemini classifier + rule-based fallback | 🚧 |
| Triage rule (below 0.6 or ambiguous) | 🚧 |
| PII redaction before the AI call | 🚧 |
| Tracking with ID + token, status history | 🚧 |
| Withdraw and delete | 🚧 |
| English / Hindi / Odia UI | 🚧 |
| Assisted mode | 🚧 |
| Offline drafts | 🚧 |
| Officer dashboard + audit log | 🚧 |
| Voice input | 📌 planned |
| CPGRAMS / state grievance portal integration | 📌 planned |

✅ done and tested &nbsp; 🚧 in progress &nbsp; 📌 planned

## Roadmap

1. **Voice input** in Odia and Hindi for people who cannot type.
2. **SMS and missed-call filing** for basic phones.
3. **Forwarding to CPGRAMS** and state grievance portals through their APIs.
4. **Duplicate detection:** merge many reports of the same problem into one ticket.
5. **SLA escalation:** if no officer acts in time, the ticket moves to a senior officer.
6. **First rollout:** a few wards in one Bhubaneswar zone, then the whole city.


*College: Siksha 'O' Anusandhan* · Built for **Code Relay 5.0**, IIT Bhubaneswar.

<img src="assets/divider.svg" width="100%" alt=""/>

<div align="center">

**Synthetic demo data only. Not connected to any real government system.**

*Built so the last person in the line is not left behind.*

</div>
