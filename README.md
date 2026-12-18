# 🏗️ Chantier360
### AI-Powered Construction Takeoff, Contract Intelligence & Project Management

<div align="center">

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-DRF-092E20?style=for-the-badge&logo=django&logoColor=white)
![React](https://img.shields.io/badge/React-Frontend-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Claude AI](https://img.shields.io/badge/Anthropic-Claude_AI-D97757?style=for-the-badge)

**Material takeoff, contract review, and site operations in one workspace.**

</div>

---

## 📖 Overview

**Chantier360** helps contractors and engineers in Mali and across West Africa estimate building quantities, review construction contracts, and track project operations using **Django REST Framework, React, PostgreSQL, and Anthropic Claude AI**.

---

## ✨ Key Features

- **AI Quantity Takeoff:** Upload drawings to estimate materials, equipment, and early-stage resource needs.
- **Contract Intelligence:** Extract clauses, deliverables, milestones, and review risks with Claude AI *(decision support, not legal advice)*.
- **Project & Site Operations:** Manage sites, timelines, teams, documents, and progress dashboards.
- **Auth & Notifications:** Email OTP, Google OAuth 2.0, role-based access, and transactional emails via SendGrid.

---

## 🏗️ System Architecture

```text
React Dashboard ──► REST API / Multipart ──► Django REST Framework (Python 3.11+)
                                                     │
                        ┌────────────────────────────┼────────────────────────────┐
                        ▼                            ▼                            ▼
             Auth & Permissions             Projects & Sites              Claude AI Services
                                                     │
                                                     ▼
                                        PostgreSQL + SendGrid / OAuth
```

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python 3.11+, Django, Django REST Framework |
| **Frontend** | React, JavaScript, Axios, CSS |
| **Database & AI** | PostgreSQL, Anthropic Claude API |
| **Auth & Email** | Google OAuth 2.0, Email OTP, SendGrid |

---

## 🚀 Getting Started

```bash
git clone [https://github.com/tidiani-max/chantier360.git](https://github.com/tidiani-max/chantier360.git)
cd chantier360
```

### Backend
```bash
cd backend
python3 -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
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

## 🗺️ Roadmap

- [ ] Automated PDF & Word takeoff reports
- [ ] Real-time site collaboration & mobile field workflows
- [ ] Deeper multi-market construction analytics

**Author:** Cheick Tidiani Diawara ([@tidiani-max](https://github.com/tidiani-max))
