# 🌟 Hiredge — Next-Generation Career Intelligence & Fair Hiring Platform

<div align="center">

<img src="frontend/public/hiredge-logo.jpg" alt="Hiredge Logo" width="120" height="120" style="border-radius: 50%; box-shadow: 0 4px 20px rgba(193, 95, 60, 0.25);" />

### *Bridging The Gap Between Talent and Opportunity with Radical Empathy and Measurable Fairness*

[![Hiredge Security & CI Pipeline](https://github.com/Harshit-Mehta-Dev/Hiredge/actions/workflows/ci.yml/badge.svg)](https://github.com/Harshit-Mehta-Dev/Hiredge/actions/workflows/ci.yml)
[![Live Production](https://img.shields.io/badge/Live%20Platform-hiredge.pages.dev-C15F3C?style=flat&logo=cloudflare)](https://hiredge.pages.dev)
[![Architecture Monorepo](https://img.shields.io/badge/Architecture-Monorepo%20(React%20%7C%20Node%20%7C%20Spring%20Boot)-blue)](ARCHITECTURE.md)
[![Security Audited](https://img.shields.io/badge/Security-Gitleaks%20%2B%20AES--256-green)](#-security--compliance-safeguards)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

---

## 📖 Table of Contents
- [✨ What is Hiredge?](#-what-is-hiredge)
- [🏛️ Monorepo Architecture Overview](#️-monorepo-architecture-overview)
- [🌿 Branching Strategy & Git Topology](#-branching-strategy--git-topology)
- [🚀 Quick Start & Local Setup](#-quick-start--local-setup)
- [🛡️ Security & Compliance Safeguards](#️-security--compliance-safeguards)
- [🤖 Automated CI/CD & Deployments](#-automated-cicd--deployments)
- [📑 Detailed Documentation Index](#-detailed-documentation-index)
- [🤝 Contributing Guidelines](#-contributing-guidelines)

---

## ✨ What is Hiredge?

Traditional recruiting reduces people to static keywords on paper, triggering biased keyword screening, algorithmic resume discards, and opaque applicant black holes. 

**Hiredge** restores humanity, transparency, and scientific fairness to hiring:
- **Dual-Gateway Access Architecture**: Isolated portals for **Candidates** (individual jobseekers) and **Recruiters** (corporate talent teams with mandatory 2FA OTP & domain binding).
- **Cognitive Competency Resonance**: Evaluates critical thinking, portfolio substance, and problem-solving agility beyond rigid resume keywords.
- **EEOC-Compliant Bias Mitigation**: Real-time Disparate Impact Ratio (DIR) governance ensuring objective and non-discriminatory hiring pipelines.
- **Tactile, Thoughtful User Experience**: Web Audio synthetic mechanical switch feedback, animated hand-drawn sketch ornaments, tactile drawers, and dark/light adaptive interfaces.
- **Enterprise-Grade Protection**: Cloudflare Turnstile anti-bot gates, Google OAuth 2.0 Identity verification, and zero persistent credential tracking.

---

## 🏛️ Monorepo Architecture Overview

The repository is organized into distinct, modular subsystems designed for independent development, testing, and deployment:

```
Hiredge/
├── .github/
│   └── workflows/
│       └── ci.yml               # Multi-job Gitleaks, Security, Build & Deploy Pipeline
├── frontend/                     # React 18 + Vite + Tailwind CSS + Framer Motion
│   ├── src/
│   │   ├── components/          # LandingPage, AuthSection, CloudflareTurnstile, HandDrawn...
│   │   ├── security/            # googleAuth.js, inputSanitizer.js
│   │   └── utils/               # sound.js (Web Audio synthesizer)
│   ├── README.md                # Dedicated frontend documentation
│   └── package.json
├── server/                       # Node.js + Express + MongoDB Persistence Gateway
│   ├── db.js                    # MongoDB Connection & Auto-Health check
│   ├── server.js                # REST API endpoints & Health routing
│   ├── .env.example             # Safe template for local credentials
│   └── README.md                # Dedicated Node.js server documentation
├── backend/                      # Java 17 + Spring Boot 3 Enterprise Intelligence
│   ├── src/main/java/           # Semantic matching, BiasAuditService, SkillGap analysis
│   ├── pom.xml                  # Maven dependencies & build definitions
│   └── README.md                # Dedicated Spring Boot documentation
├── ARCHITECTURE.md              # Deep-dive system architecture specification
└── README.md                    # Root repository overview (this file)
```

---

## 🌿 Branching Strategy & Git Topology

This repository maintains clean, specialized branches for maximum stability and parallel evolution:

| Branch | Purpose | Target Environment |
|---|---|---|
| `main` | Production release monorepo with complete orchestration, CI/CD, and docs | Production |
| `frontend` | Dedicated client-side application (React, Vite, UI components, assets) | Cloudflare Pages (`hiredge.pages.dev`) |
| `backend` | Enterprise Spring Boot core (Matching engine, Bias Audit, Analytics) | Cloud / Containerized Cluster |
| `server` | Node.js / Express lightweight API gateway & MongoDB service | App Service / Render / Railway |

---

## 🚀 Quick Start & Local Setup

### Prerequisites
- **Node.js**: v18+ or v20+
- **Java JDK**: 17+ (for Spring Boot backend)
- **Maven**: 3.8+ (for Spring Boot backend)
- **Git**

### 1. Clone Repository
```bash
git clone https://github.com/Harshit-Mehta-Dev/Hiredge.git
cd Hiredge
```

### 2. Frontend Development
```bash
cd frontend
npm install
npm run dev
# Opens at http://localhost:5173
```

To build for production:
```bash
npm run build
# Compiles optimized bundle to frontend/dist/
```

### 3. Node.js Persistence Server
```bash
cd server
npm install
cp .env.example .env
# Fill in your MONGODB_URI and GOOGLE_CLIENT_ID
npm start
# Runs at http://localhost:5000
```

### 4. Java Spring Boot Service
```bash
cd backend
./mvnw clean install
./mvnw spring-boot:run
# Starts enterprise service at http://localhost:8080
```

---

## 🛡️ Security & Compliance Safeguards

- **Zero-Secret Commits**: Scanned on every push with `.gitleaks.toml` configuration and pre-commit security verification.
- **Cloudflare Turnstile**: Interactive bot detection protecting both Candidate and Recruiter access routes.
- **Client-Side Input Sanitization**: DOMPurify and strict email normalization to defend against XSS and injection.
- **DDoS & Brute-Force Rate Limiting**: In-memory token bucket rate limiting on authentication and Captcha verification endpoints.
- **Private Data Protection**: Sensitive `.env` files are strictly excluded via root and child `.gitignore` rules.

---

## 🤖 Automated CI/CD & Deployments

The automated pipeline defined in `.github/workflows/ci.yml` runs across every pull request and push:

```mermaid
flowchart LR
    A[Push / PR] --> B[Gitleaks Secret Scanner]
    B --> C[Security Audit & Secret Check]
    C --> D[Frontend Production Build]
    C --> E[Backend Validation]
    D --> F[Automated Cloudflare Pages Deploy]
```

1. **Gitleaks Secret Detection**: Validates commit history to ensure zero credentials or tokens exist.
2. **Security Audit**: Asserts `.gitignore` coverage and absence of unencrypted `.env` files.
3. **Frontend Production Build**: Executes `npm run build` with Vite to ensure code quality.
4. **Cloudflare Pages Deployment**: Deploys the production bundle automatically when configured with `CLOUDFLARE_API_TOKEN`.
5. **Backend Verification**: Syntax-checks JavaScript modules and validates environment templates.

---

## 📑 Detailed Documentation Index

For deep dives into individual components:
- [System Architecture & Data Flows (ARCHITECTURE.md)](ARCHITECTURE.md)
- [Frontend Documentation & Components Guide (frontend/README.md)](frontend/README.md)
- [Node.js Persistence Gateway Guide (server/README.md)](server/README.md)
- [Spring Boot Service Architecture (backend/README.md)](backend/README.md)
- [MongoDB Atlas Setup Guide (MONGODB_SETUP.md)](MONGODB_SETUP.md)

---

## 🤝 Contributing Guidelines

1. Fork the repository and create a feature branch (`git checkout -b feature/amazing-feature`).
2. Adhere to code style and ensure all tests pass (`npm run build` or `./mvnw test`).
3. Commit your changes using conventional commit messages (`feat: add new capability`).
4. Push to your branch and submit a Pull Request targeting `main`.

---

<div align="center">
<b>Hiredge</b> — Empowering Human Potential Through Transparent Intelligence.
</div>
