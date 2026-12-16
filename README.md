<div align="center">

# 🏗️ Chantier360

### AI-Assisted Construction Takeoff, Contract Analysis & Project Management Platform

<p>
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Django-REST_Framework-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django" />
  <img src="https://img.shields.io/badge/React-Frontend-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Claude_AI-Anthropic-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude AI" />
</p>

<p>
  <strong>Built for contractors, engineers, and construction firms in Mali 🇲🇱</strong><br/>
  Streamlining quantity takeoffs, contract auditing, and site operations in one unified workspace.
</p>

[Features](#-features) • [Architecture](#-project-architecture) • [Tech Stack](#-tech-stack) • [Getting Started](#-getting-started) • [API Modules](#-main-api-modules) • [Roadmap](#-roadmap)

</div>

---

## 📖 Overview

**Chantier360** is an AI-powered construction management and quantity takeoff platform designed around Malian engineering workflows and reporting standards. By combining automated blueprint parsing with intelligent contract auditing, it eliminates manual estimation bottlenecks and keeps site teams aligned from pre-construction to handover.

---

## ✨ Features

### 🧠 AI Intelligence
* 📐 **Automated Quantity Takeoff** — Upload architectural and structural drawings to extract material quantities, equipment needs, and resource estimates via Claude AI.
* 📄 **Smart Contract Auditing** — Parse construction agreements to automatically surface key deliverables, payment milestones, and high-risk clauses.

### 🏗️ Site & Team Operations
* 👷 **Centralized Project Management** — Coordinate multiple construction sites, timelines, and contractor assignments from a single hub.
* 📊 **Real-Time Analytics & Tracking** — Monitor resource allocation, budget progress, and site milestones with visual dashboards.
* 📁 **Document Version Control** — Maintain an organized, searchable repository for blueprints, revisions, and signed contracts.

### 🔒 Security & Localization
* 🔐 **Multi-Provider Authentication** — Secure access via Google OAuth 2.0, Email OTP verification, and automated SendGrid password recovery.
* 🇲🇱 **Tailored for Mali** — Structured to match local construction workflows, regional reporting formats, and industry practices.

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
