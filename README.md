# 🏗️ Chantier360
### AI-Assisted Construction Takeoff, Contract Analysis & Project Management Platform

<p>
  <img src="https://shields.io" alt="Python" />
  <img src="https://shields.io" alt="Django" />
  <img src="https://shields.io" alt="React" />
  <img src="https://shields.io" alt="PostgreSQL" />
  <img src="https://shields.io" alt="Claude AI" />
</p>



> An AI-powered construction management and quantity takeoff platform built for contractors, engineers, and construction companies in Mali. Chantier360 streamlines building drawing estimation, contract analysis, project management, and team collaboration to improve site productivity and decision-making.

---

## 🏛️ Project Architecture

```text
┌────────────────────────────────────────────────────────────────┐
│                  React Web Dashboard (Frontend)                │
│     Drawing Uploads  •  Takeoff Review  •  Site Analytics      │
└───────────────────────────────┬────────────────────────────────┘
                                │ REST API (JSON / Multipart)
                                ▼
┌────────────────────────────────────────────────────────────────┐
│             Django REST Framework API (Backend)                │
│                                                                │
│  ┌──────────────────────────┐  ┌────────────────────────────┐  │
│  │ Auth & Project Core      │  │ AI Takeoff & Contract Lab  │  │
│  │ • Google OAuth & OTP     │  │ • Building Drawing Parser  │  │
│  │ • Sites & Resource Logs  │  │ • Contract Clause Auditor  │  │
│  └────────────┬─────────────┘  └─────────────┬──────────────┘  │
└───────────────┼──────────────────────────────┼─────────────────┘
                │                              │
                ▼                              ▼
     ┌─────────────────────┐        ┌─────────────────────┐
     │     PostgreSQL      │        │  Anthropic Claude   │
     │ (Projects & Bills)  │        │   & SendGrid APIs   │
     └─────────────────────┘        └─────────────────────┘
```

The repository is organized into two main applications:

- **`backend/`**: Built with Django & Django REST Framework. Handles authentication, project management, AI building drawing takeoff estimation, AI contract analysis, email verification, database operations, and REST APIs.
- **`frontend/`**: Built with React. Provides a modern dashboard for project management, drawing and contract uploads, takeoff review, analytics, and user administration.

---

## ✨ Features

- 📐 **AI Building Drawing & Takeoff Estimation** — Automated analysis of architectural and structural drawings with Claude AI to estimate materials, equipment, and resource requirements
- 📄 **AI-Powered Contract Analysis** — Intelligent review of construction agreements with Claude AI to extract deliverables, milestones, and risk clauses
- 👷 **Construction Project Management** — Centralized workflows for managing sites, schedules, and contractor teams
- 🔐 **Secure Authentication** — Multi-provider login with Email OTP & Google OAuth
- 📊 **Project Dashboards & Progress Tracking** — Real-time visibility into resource allocation and site milestones
- 📁 **Drawing & Contract Storage** — Organized project document repository and version management
- 📧 **Email Verification & Password Recovery** — Automated transactional emails via SendGrid
- 🇲🇱 **Tailored for the Malian Construction Industry** — Built around local engineering workflows and reporting standards

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python 3.11+, Django, Django REST Framework |
| **Frontend** | React, JavaScript, Axios, CSS |
| **Database** | PostgreSQL |
| **AI & Integrations** | Anthropic Claude API, Google OAuth 2.0, SendGrid |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.11+
- Node.js 18+
- PostgreSQL

### Installation

Clone the repository:

```bash
git clone https://github.com/tidiani-max/chantier360.git
cd chantier360
```

### Backend

```bash
cd backend

python -m venv venv
source venv/bin/activate

pip install -r requirements.txt

cp .env.example .env

python manage.py migrate

python manage.py runserver
```

### Frontend

```bash
cd frontend

npm install

npm start
```

---

## 🔑 Environment Variables

Create a `.env` file inside the `backend` directory.

Required services include:

- Anthropic Claude API
- SendGrid
- Google OAuth (optional)

Refer to `.env.example` for the complete configuration.

---

## 📡 Main API Modules

- **Authentication** — Google OAuth 2.0, Email OTP, password recovery
- **Projects** — Site creation, timelines, team workflows
- **Building Drawings & Takeoff Estimation** — Blueprint ingestion, material, equipment, and resource estimation
- **Contracts & AI Analysis** — Contract upload, automated clause and risk extraction
- **User Profiles** — Role-based access and organization settings

---

## 🗺️ Roadmap

- PDF & Word takeoff report generation
- Project progress monitoring
- Advanced analytics dashboard
- Team collaboration
- Mobile application

---

## 📄 License

This project is intended for educational and commercial use.
