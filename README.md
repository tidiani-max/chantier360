# 🏗️ Chantier360

### AI-Powered Construction Takeoff, Contract Intelligence & Project Management Platform

<div align="center">

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-Backend-092E20?style=for-the-badge&logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/Django_REST_Framework-API-CC0000?style=for-the-badge&logo=django&logoColor=white)
![React](https://img.shields.io/badge/React-Frontend-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Claude AI](https://img.shields.io/badge/Anthropic-Claude_AI-D97757?style=for-the-badge)

**Bringing intelligence, automation, and operational visibility to construction projects.**

A construction technology platform designed to simplify building quantity estimation, analyze construction contracts, and centralize project operations for contractors, engineers, and construction companies.

[Overview](#-overview) • [Features](#-key-features) • [Architecture](#️-system-architecture) • [Tech Stack](#️-technology-stack) • [Installation](#-getting-started) • [Roadmap](#-roadmap)

</div>

---

## 📖 Overview

**Chantier360** is an AI-assisted construction management platform designed to improve how construction professionals estimate building materials, review contractual documents, and manage project operations.

Built with **Django REST Framework, React, PostgreSQL, and Anthropic Claude AI**, the platform combines traditional project management capabilities with AI-assisted document intelligence.

Construction projects often involve complex architectural drawings, extensive material calculations, contractual obligations, and coordination between multiple stakeholders.

Chantier360 addresses these challenges through an integrated workspace that supports:

- Automated analysis of architectural and structural drawings.
- AI-assisted material and quantity takeoff estimation.
- Construction contract analysis and clause identification.
- Centralized project and construction site management.
- Team coordination and resource tracking.
- Project documentation and progress visibility.

The platform is tailored to the operational context of the **Malian construction industry**, with the broader vision of making intelligent construction management tools more accessible across African markets.

---

## ✨ Key Features

### 📐 1. AI Building Drawing & Quantity Takeoff

Simplifies the process of analyzing construction drawings and estimating project requirements.

- **Drawing Analysis:** Processes uploaded architectural and structural drawings using AI-assisted analysis.
- **Material Estimation:** Supports the identification and estimation of construction materials.
- **Resource Planning:** Helps identify equipment and resource requirements.
- **Takeoff Review:** Provides an interface for reviewing and validating generated estimation results.
- **Engineering Assistance:** Reduces repetitive manual document interpretation and supports early-stage project estimation.

### 📄 2. AI-Powered Construction Contract Analysis

Uses Anthropic Claude AI to assist construction professionals in reviewing contractual documents.

- **Document Analysis:** Processes uploaded construction agreements.
- **Clause Extraction:** Identifies important contractual clauses and obligations.
- **Deliverables Identification:** Extracts project responsibilities and expected deliverables.
- **Milestone Analysis:** Helps identify contractual deadlines and project milestones.
- **Risk Identification:** Highlights potentially important contractual conditions requiring further review.

*AI-generated contract analysis is intended to support professional review, not replace legal advice.*

### 👷 3. Construction Project Management

Centralizes essential construction project information.

- Project and construction site management.
- Project timelines and milestone organization.
- Contractor and team coordination.
- Resource and site activity tracking.
- Centralized project information.

### 🔐 4. Authentication & Access Management

Provides authentication and account management functionality.

- Email-based OTP verification.
- Google OAuth 2.0 authentication.
- Password recovery workflows.
- User profile management.
- Role-based access capabilities.

### 📊 5. Project Dashboard & Monitoring

Provides a centralized interface for accessing project information.

- Project overview and status visibility.
- Construction site information.
- Resource allocation visibility.
- Progress and milestone tracking.
- Administrative management interfaces.

### 📁 6. Document Management

Organizes important construction project documents.

- Architectural and structural drawing uploads.
- Construction contract uploads.
- Project document organization.
- Centralized access to project-related files.

### 📧 7. Transactional Email Integration

Uses SendGrid to support automated email communication.

- Email verification.
- OTP delivery.
- Password recovery notifications.
- Account-related transactional emails.

---

## 🏗️ System Architecture

Chantier360 follows a client-server architecture with a React frontend communicating with a Django REST Framework backend through RESTful APIs.

The backend manages business logic, authentication, project operations, AI integrations, and database persistence.

```text
                    CLIENT APPLICATION
              ┌───────────────────────────┐
              │                           │
              │      React Dashboard      │
              │                           │
              │  Project Management       │
              │  Drawing Uploads          │
              │  Takeoff Review           │
              │  Contract Analysis        │
              │  Analytics & Admin        │
              │                           │
              └─────────────┬─────────────┘
                            │
                     REST API (JSON)
                     Multipart Uploads
                            │
                            ▼
              ┌───────────────────────────┐
              │                           │
              │    Django REST Framework  │
              │                           │
              │       Python 3.11+        │
              │                           │
              └─────────────┬─────────────┘
                            │
          ┌─────────────────┼─────────────────┐
          │                 │                 │
          ▼                 ▼                 ▼
  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
  │ Auth & Users │  │ Project Core │  │ AI Services  │
  ├──────────────┤  ├──────────────┤  ├──────────────┤
  │ Google OAuth │  │ Sites        │  │ Drawing      │
  │ Email OTP    │  │ Resources    │  │ Takeoff      │
  │ User Profiles│  │ Timelines    │  │ Contract     │
  │ Permissions  │  │ Documents    │  │ Analysis     │
  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘
         │                 │                 │
         └─────────────────┼─────────────────┘
                           │
             ┌─────────────┴─────────────┐
             │                           │
             ▼                           ▼
    ┌──────────────────┐       ┌──────────────────┐
    │   PostgreSQL     │       │ External APIs    │
    │                  │       │                  │
    │ Users & Projects │       │ Anthropic Claude │
    │ Site Data        │       │ Google OAuth     │
    │ Documents        │       │ SendGrid         │
    └──────────────────┘       └──────────────────┘
```

### Architecture Principles

- **Modular Backend:** Separates authentication, project management, AI processing, and business logic.
- **RESTful Communication:** Uses Django REST Framework to expose application functionality through structured APIs.
- **AI Integration:** Connects external AI services to construction-specific workflows.
- **Relational Persistence:** Uses PostgreSQL for structured application data.
- **Frontend Separation:** Keeps the React user interface independent of backend business logic.

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Backend Language | Python 3.11+ |
| Backend Framework | Django |
| API Framework | Django REST Framework |
| Frontend | React |
| Frontend Language | JavaScript |
| HTTP Client | Axios |
| Styling | CSS |
| Database | PostgreSQL |
| AI Integration | Anthropic Claude API |
| Authentication | Google OAuth 2.0, Email OTP |
| Email Services | SendGrid |
| API Communication | REST / JSON / Multipart Uploads |

---

## 📂 Repository Structure

```text
chantier360/
│
├── backend/
│   │
│   ├── manage.py
│   ├── requirements.txt
│   ├── .env.example
│   │
│   ├── apps/
│   │   ├── authentication/     # Authentication and user management
│   │   ├── projects/            # Construction project management
│   │   ├── sites/               # Construction site operations
│   │   ├── takeoff/             # Drawing and quantity estimation
│   │   ├── contracts/           # Contract analysis
│   │   └── ...
│   │
│   └── ...
│
├── frontend/
│   │
│   ├── public/                  # Static assets
│   ├── src/
│   │   ├── components/          # Reusable UI components
│   │   ├── pages/               # Application pages
│   │   ├── services/            # API communication
│   │   ├── hooks/               # Custom React hooks
│   │   ├── assets/              # Images and other assets
│   │   └── ...
│   │
│   └── package.json
│
└── README.md
```

*Note: The structure above illustrates the logical organization of the application. Adjust directory names to match the actual repository.*

---

## 🚀 Getting Started

Follow the instructions below to run Chantier360 locally.

### Prerequisites

Make sure the following tools are installed:

- [Python 3.11+](https://www.python.org/downloads/)
- [Node.js 18+](https://nodejs.org/)
- [PostgreSQL](https://www.postgresql.org/)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/tidiani-max/chantier360.git

cd chantier360
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create and activate a Python virtual environment:

**macOS / Linux**

```bash
python3 -m venv venv
source venv/bin/activate
```

**Windows**

```powershell
python -m venv venv
venv\Scripts\activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create your environment configuration:

```bash
cp .env.example .env
```

Configure the required credentials and application settings.

Typical integrations include:

| Variable Category | Purpose |
|---|---|
| Django Settings | Secret key and application configuration |
| PostgreSQL | Database connection |
| Anthropic | Claude API authentication |
| SendGrid | Transactional email delivery |
| Google OAuth | Third-party authentication |

Never commit API keys, database passwords, or other sensitive credentials to version control.

### 4. Initialize the Database

Ensure PostgreSQL is running and the configured database exists.

Run the migrations:

```bash
python manage.py migrate
```

Create an administrative account if required:

```bash
python manage.py createsuperuser
```

### 5. Start the Backend

```bash
python manage.py runserver
```

The Django development server will typically be available at:

```text
http://127.0.0.1:8000/
```

### 6. Frontend Setup

Open another terminal and navigate to the frontend:

```bash
cd frontend
```

Install the dependencies:

```bash
npm install
```

Start the React development server:

```bash
npm start
```

The frontend will typically be available at:

```text
http://localhost:3000/
```

> Note: The actual development ports and startup commands may vary depending on the project configuration.

---

## 🔑 External Services & Integrations

Chantier360 integrates external services to support its AI, authentication, and communication workflows.

| Service | Integration Purpose |
|---|---|
| Anthropic Claude | AI-assisted drawing and contract analysis |
| Google OAuth 2.0 | Third-party authentication |
| SendGrid | Transactional email delivery |
| PostgreSQL | Persistent relational data storage |

### API Configuration

Before using external integrations, ensure that:

- Anthropic API credentials are configured.
- Google OAuth credentials are registered and configured.
- SendGrid API credentials and sender verification are configured.
- PostgreSQL connection settings are correct.

Refer to `backend/.env.example` for the exact environment variable names supported by the application.

---

## 🔐 Security Considerations

Construction platforms can process sensitive business information, contractual documents, and project data.

Important security considerations include:

- Keep Django's `DEBUG` mode disabled in production.
- Store secret keys and API credentials securely.
- Apply authentication and permission checks to protected endpoints.
- Validate uploaded documents and restrict accepted file types.
- Apply appropriate file size limits.
- Protect sensitive construction and contractual information.
- Restrict administrative operations to authorized users.
- Use HTTPS for production API communication.
- Avoid exposing sensitive information in application logs.

---

## 🗺️ Roadmap

The following improvements represent potential development directions for Chantier360.

### Planned Enhancements

- [ ] Automated PDF quantity takeoff reports.
- [ ] Word document report generation.
- [ ] Advanced construction project analytics.
- [ ] Enhanced project progress monitoring.
- [ ] Real-time team collaboration.
- [ ] Advanced resource planning and tracking.
- [ ] Improved drawing interpretation and estimation accuracy.
- [ ] Mobile application for construction site operations.
- [ ] Expanded support for African construction workflows.

---

## 🌍 Vision

Chantier360 aims to contribute to the digital transformation of the construction industry by bringing AI-assisted estimation, contract intelligence, and project management into one unified platform.

Starting with the Malian construction ecosystem, the broader objective is to develop accessible construction technology that helps engineers, contractors, and construction businesses make better-informed decisions, improve operational efficiency, and manage projects more effectively.

---

## 👨‍💻 Author

**Cheick Tidiani Diawara**

Software Engineer | Backend & Full-Stack Development

- GitHub: [@tidiani-max](https://github.com/tidiani-max)

---

## 📄 License

This project is intended for educational and commercial use.

Refer to the repository for applicable licensing and usage terms.

---

<div align="center">

**Chantier360 — Building Smarter, Managing Better.**

*AI • Construction Intelligence • Project Management*

</div>
