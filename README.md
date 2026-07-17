# Digital-investigation
An autonomous, multi-agent Security Operations Centre (SOC) assistant built with CrewAI, OpenRouter (GPT-4o-mini), and Streamlit — developed as part of the BNS CyberLab Cybersecurity Mentorship Programme.
# 🛡️ BNS SOC AI Agent

> **An autonomous, multi-agent Security Operations Centre (SOC) assistant built with CrewAI, OpenRouter (GPT-4o-mini), and Streamlit — developed as part of the BNS CyberLab Cybersecurity Mentorship Programme.**

---

## 📌 Table of Contents

- [Overview](#overview)
- [Live Demo](#live-demo)
- [Architecture](#architecture)
- [Agent Roles](#agent-roles)
- [Tech Stack](#tech-stack)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Sample Output](#sample-output)
- [Security Considerations](#security-considerations)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Acknowledgements](#acknowledgements)
- [Licence](#licence)

---

## Overview

The **BNS SOC AI Agent** is a multi-agent cybersecurity automation system that replicates core Security Operations Centre analyst workflows using autonomous AI agents. Given a security alert or threat indicator, the crew of specialised agents collaborates to:

1. **Triage** the incoming alert and assess severity
2. **Investigate** the threat using enrichment data
3. **Correlate** indicators of compromise (IOCs) across context
4. **Generate** a structured incident report with recommended remediation actions

This project was built and tested within the **BNS CyberLab** internship environment as a practical application of AI-driven SOC automation, demonstrating how Large Language Models can augment — not replace — human analysts by handling high-volume, repetitive triage tasks at machine speed.

---

## Live Demo

> Streamlit UI — run locally following the [Installation](#installation) steps.

```
streamlit run app.py
```

![SOC Agent Streamlit UI](docs/screenshots/streamlit_ui.png)
<!-- Replace with actual screenshot path once committed -->

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Streamlit UI                         │
│              (Alert Input / Report Display)                 │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                     CrewAI Orchestrator                     │
│                  (Sequential Agent Pipeline)                │
└────────┬──────────────┬──────────────┬──────────────────────┘
         │              │              │
         ▼              ▼              ▼
  ┌─────────────┐ ┌──────────────┐ ┌──────────────────────┐
  │   Triage    │ │ Investigator │ │   Report Writer      │
  │   Agent     │ │   Agent      │ │   Agent              │
  │             │ │              │ │                      │
  │ Classifies  │ │ Enriches     │ │ Compiles structured  │
  │ severity    │ │ IOCs, maps   │ │ incident report with │
  │ & alert     │ │ MITRE ATT&CK │ │ recommended actions  │
  │ type        │ │ techniques   │ │                      │
  └─────────────┘ └──────────────┘ └──────────────────────┘
         │              │              │
         └──────────────┴──────────────┘
                        │
                        ▼
          ┌─────────────────────────────┐
          │   OpenRouter API            │
          │   Model: GPT-4o-mini        │
          │   (via openai-compatible    │
          │    endpoint)                │
          └─────────────────────────────┘
```

---

## Agent Roles

| Agent | Role | Responsibilities |
|---|---|---|
| **Triage Agent** | First Responder | Parses the incoming alert; classifies threat type (phishing, malware, brute force, DDoS, etc.); assigns initial severity (P1–P4) |
| **Investigator Agent** | Threat Analyst | Enriches IOCs; maps observed TTPs to MITRE ATT&CK framework; identifies affected systems and potential blast radius |
| **Report Writer Agent** | Documentation | Synthesises findings into a structured Incident Report; recommends containment, eradication, and recovery actions |

---

## Tech Stack

| Component | Technology |
|---|---|
| Agent Framework | [CrewAI](https://github.com/crewAIInc/crewAI) |
| LLM Provider | [OpenRouter](https://openrouter.ai) — `openai/gpt-4o-mini` |
| UI | [Streamlit](https://streamlit.io) |
| Language | Python 3.11+ |
| Environment Management | `python-dotenv` |
| API Communication | `openai` SDK (OpenRouter-compatible) |

---

## Features

- **Multi-agent collaboration** — specialised agents with distinct roles and goals, coordinated by CrewAI's sequential pipeline
- **MITRE ATT&CK mapping** — investigator agent contextualises threats against the ATT&CK framework (tactics, techniques, sub-techniques)
- **Severity classification** — automatic P1–P4 prioritisation based on alert content
- **Structured incident reports** — machine-generated reports following SOC documentation standards
- **Streamlit dashboard** — clean web UI for alert submission and report retrieval
- **OpenRouter integration** — access to frontier models via a single unified API endpoint
- **Extensible agent design** — additional agents (e.g. Threat Hunter, Forensics Agent) can be added modularly

---

## Prerequisites

- Python **3.10 – 3.13** (CrewAI requirement)
- An [OpenRouter](https://openrouter.ai) API key (free tier available)
- `git`
- `pip` or `uv` (recommended by CrewAI)

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/bns-soc-ai-agent.git
cd bns-soc-ai-agent
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

Or using `uv` (faster):

```bash
pip install uv
uv pip install -r requirements.txt
```

### 4. Configure environment variables

```bash
cp .env.example .env
```

Edit `.env` and add your credentials (see [Configuration](#configuration)).

### 5. Run the application

```bash
streamlit run app.py
```

Open your browser at `http://localhost:8501`

---

## Configuration

Create a `.env` file in the project root with the following variables:

```env
# OpenRouter API Key — obtain from https://openrouter.ai/keys
OPENROUTER_API_KEY=sk-or-v1-xxxxxxxxxxxxxxxxxxxxxxxxxxxx

# Model identifier (OpenRouter format)
MODEL_ID=openai/gpt-4o-mini

# Optional: OpenRouter base URL (default shown)
OPENROUTER_BASE_URL=https://openrouter.ai/api/v1

# Optional: App title shown in Streamlit
APP_TITLE=BNS SOC AI Agent
```

> **Never commit your `.env` file.** It is listed in `.gitignore` by default.

---

## Usage

### Via Streamlit UI

1. Launch the app: `streamlit run app.py`
2. Paste or type a security alert into the input field
3. Click **"Analyse Alert"**
4. The agent crew runs sequentially — progress is shown in the UI
5. The final incident report is displayed and can be copied or exported

### Via Python (headless)

```python
from crew import SOCCrew

alert = """
ALERT: Multiple failed SSH login attempts detected from IP 192.168.1.45
targeting server prod-db-01. 247 attempts in 3 minutes. 
Threshold: 10 attempts/minute. Severity: HIGH.
"""

crew = SOCCrew()
result = crew.run(alert=alert)
print(result)
```

### Example alert inputs

```
Suspicious PowerShell execution detected on endpoint DESKTOP-ABC123.
Command: powershell -enc JABzAD0ATgBlAHcALQBPAGIAag...
Parent process: winword.exe | Time: 2026-04-14 18:32:11 UTC
```

```
Phishing email received by 3 users. Subject: "Urgent: Your account will be suspended"
Sender: no-reply@micros0ft-support.com | Contains link: http://malicious-domain.xyz/login
Attachment: invoice_april2026.pdf.exe
```

---

## Project Structure

```
bns-soc-ai-agent/
│
├── app.py                  # Streamlit UI entry point
├── crew.py                 # CrewAI crew definition and orchestration
├── agents.py               # Agent definitions (Triage, Investigator, Report Writer)
├── tasks.py                # Task definitions for each agent
├── tools.py                # Custom tools (IOC enrichment, MITRE lookup, etc.)
│
├── config/
│   └── settings.py         # App-wide configuration loader
│
├── prompts/
│   ├── triage.txt          # System prompt for Triage Agent
│   ├── investigator.txt    # System prompt for Investigator Agent
│   └── report_writer.txt   # System prompt for Report Writer Agent
│
├── docs/
│   └── screenshots/        # UI and output screenshots
│
├── tests/
│   ├── test_agents.py      # Unit tests for agent logic
│   └── test_crew.py        # Integration tests for full crew run
│
├── sample_alerts/          # Example alert inputs for testing
│   ├── brute_force.txt
│   ├── phishing.txt
│   └── malware_exec.txt
│
├── .env.example            # Environment variable template
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Sample Output

Below is an example of the structured incident report generated by the Report Writer Agent:

```
════════════════════════════════════════════════════
       BNS SOC AI AGENT — INCIDENT REPORT
════════════════════════════════════════════════════

INCIDENT ID:     INC-2026-0414-001
DATE/TIME:       2026-04-14 18:35:22 UTC
SEVERITY:        P2 — HIGH
CLASSIFICATION:  Credential Brute Force / Unauthorised Access Attempt

─── TRIAGE SUMMARY ────────────────────────────────
Alert Type:      SSH Brute Force
Source IP:       192.168.1.45
Target:          prod-db-01 (10.0.0.22)
Attempts:        247 in 180 seconds
Status:          ACTIVE — login not yet successful

─── THREAT INVESTIGATION ───────────────────────────
MITRE ATT&CK:
  Tactic:        Credential Access (TA0006)
  Technique:     Brute Force — Password Guessing (T1110.001)

IOC Enrichment:
  Source IP:     192.168.1.45 — Internal subnet; possible compromised host
  Pattern:       Sequential username enumeration detected
  Affected:      prod-db-01 hosts PostgreSQL (port 5432 also exposed)

─── RECOMMENDED ACTIONS ────────────────────────────
IMMEDIATE (P1 — within 1 hour):
  [1] Block 192.168.1.45 at perimeter firewall
  [2] Lock all accounts targeted in the attempt
  [3] Isolate prod-db-01 from network pending investigation

SHORT-TERM (within 24 hours):
  [4] Investigate 192.168.1.45 for signs of compromise
  [5] Enable MFA on all SSH access points
  [6] Restrict SSH to VPN-only access

LONG-TERM:
  [7] Implement fail2ban or equivalent on all servers
  [8] Review and harden SSH configuration (disable root login)
  [9] Deploy NBAD to detect future brute-force patterns early

─── ANALYST NOTES ──────────────────────────────────
Generated by BNS SOC AI Agent v1.0 | BNS CyberLab Internship
Review and validate all recommendations before action.
════════════════════════════════════════════════════
```

---

## Security Considerations

- **API keys** must be stored in `.env` and never hardcoded or committed to version control
- **Alert inputs** may contain sensitive organisational data — do not use a public OpenRouter key in production without data handling policies in place
- **LLM outputs are advisory** — all generated incident reports must be reviewed by a qualified analyst before action is taken
- This project is designed for **educational and lab environments**; additional hardening is required before production SOC deployment
- Consider **rate limiting** OpenRouter API calls to avoid unexpected billing in high-volume scenarios

---

## Roadmap

- [ ] Add a **Threat Hunter Agent** for proactive IOC search across log sources
- [ ] Integrate **VirusTotal API** for real-time file/URL/IP enrichment
- [ ] Add **Splunk HEC** output to forward reports directly to SIEM
- [ ] Build a **PCAP analysis agent** using Wireshark/tshark subprocess calls
- [ ] Add **email alert ingestion** via Gmail API (IMAP pipeline)
- [ ] Deploy to **Streamlit Cloud** for shared lab access
- [ ] Add **persistent incident log** with SQLite or Supabase backend
- [ ] Multi-language support (French/EN for Canadian compliance context)

---

## Contributing

Contributions are welcome. Please follow these steps:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "feat: add your feature"`
4. Push to your branch: `git push origin feature/your-feature-name`
5. Open a Pull Request with a clear description of the change

Please ensure all new agent logic includes corresponding unit tests in `/tests`.

---

## Acknowledgements

- **[BNS CyberLab Limited](https://www.bnscyberlab.com)** — for the cybersecurity mentorship programme framework and project supervision (Supervisor: Dr. Ali Benson)
- **[CrewAI](https://github.com/crewAIInc/crewAI)** — open-source multi-agent orchestration framework
- **[OpenRouter](https://openrouter.ai)** — unified LLM API gateway providing access to GPT-4o-mini
- **[Streamlit](https://streamlit.io)** — rapid UI framework for Python data and AI apps
- **MITRE ATT&CK®** — the adversary tactics and techniques knowledge base used for threat mapping

---

## Licence

This project is licensed under the **MIT Licence** — see [LICENSE](LICENSE) for details.

---

<div align="center">

Built by **Temitayo Olanrewaju** · BNS CyberLab Cybersecurity Mentorship Programme · 2026

[![BNS CyberLab](https://img.shields.io/badge/BNS%20CyberLab-Internship%20Project-0D1B2A?style=flat-square)](https://www.bnscyberlab.com)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![CrewAI](https://img.shields.io/badge/CrewAI-Multi--Agent-E8611A?style=flat-square)](https://github.com/crewAIInc/crewAI)
[![Streamlit](https://img.shields.io/badge/Streamlit-UI-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](https://streamlit.io)
[![OpenRouter](https://img.shields.io/badge/OpenRouter-GPT--4o--mini-10A37F?style=flat-square)](https://openrouter.ai)
[![Licence: MIT](https://img.shields.io/badge/Licence-MIT-yellow.svg?style=flat-square)](LICENSE)

</div>
