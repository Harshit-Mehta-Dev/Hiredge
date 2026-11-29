# 🏛️ Hiredge System Architecture Specification

## 1. Executive Summary

**Hiredge** is a distributed, high-performance career intelligence platform. It replaces superficial keyword resume filters with multi-dimensional cognitive competency scoring, verifiable domain authority checks, and algorithmic fairness enforcement.

This document details the architectural topology, communication contracts, security perimeters, and data flows governing the Hiredge ecosystem.

---

## 2. Global Topology & Domain Decomposition

```mermaid
graph TD
    subgraph Client Tier ["Client Tier (Browser / Mobile)"]
        UI["React 18 SPA (Vite + Tailwind)"]
        AudioEngine["Web Audio Synthesizer (Mechanical Keyboards)"]
        Gateways["Dual Gateway Router (Candidate vs Recruiter 2FA)"]
    end

    subgraph CDN Edge ["Edge & CDN Network"]
        CF["Cloudflare Pages CDN Edge (hiredge.pages.dev)"]
        Turnstile["Cloudflare Turnstile Anti-Bot Gateway"]
    end

    subgraph Service Tier ["Microservices Tier"]
        NodeGateway["Node.js / Express Gateway (:5000)"]
        JavaCore["Spring Boot Enterprise Intelligence (:8080)"]
    end

    subgraph Persistence Tier ["Data Persistence & Security"]
        Mongo["MongoDB Atlas Cluster (Encrypted Candidate Data)"]
        EEOCEngine["EEOC Bias Audit Store (DIR Compliance Metrics)"]
        GoogleOAuth["Google Cloud Identity Platform"]
    end

    UI --> CF
    UI --> Turnstile
    UI --> GoogleOAuth
    UI --> NodeGateway
    UI --> JavaCore
    NodeGateway --> Mongo
    JavaCore --> EEOCEngine
```

---

## 3. Subsystem Breakdown

### 3.1. Frontend Single Page Application (`/frontend`)
- **Core Framework**: React 18 with modern functional hooks and state encapsulation.
- **Build Engine**: Vite 8 with ES-module tree shaking and roll-up code splitting.
- **Styling Paradigm**: Tailwind CSS 4 with custom CSS variables for light/dark warm cream theme transitions.
- **Interactive Synthesis**:
  - `sound.js`: Native browser Web Audio API synthesizer modeling tactile mechanical switch click acoustics (3-stage: transient impact pop, bandpass noise burst, sub-resonance thump).
  - `HandDrawn.jsx`: SVG procedural vector system creating animated sketch elements, wobbly checks, and squiggly underlines.
- **Security Integrations**:
  - `CloudflareTurnstile.jsx`: Dynamic bot-deterrence gate.
  - `googleAuth.js`: Interactive OAuth2 popup protocol.
  - `inputSanitizer.js`: Pre-flight sanitization protecting against XSS and prototype poisoning.

### 3.2. Lightweight Node API Gateway (`/server`)
- **Runtime**: Node.js v20+ with Express framework.
- **Purpose**: Rapid ingestion, user profile state tracking, and health telemetry.
- **Database Connector**: Official `mongodb` Node SDK with automatic pooling, reconnect resilience, and connection health metrics.

### 3.3. Enterprise Core Intelligence (`/backend`)
- **Runtime**: Java 17, Spring Boot 3.
- **Core Engines**:
  - `SemanticMatcherService`: Computes multi-vector semantic distance between candidate skills and real role requirements.
  - `BiasAuditService`: Real-time Disparate Impact Ratio (DIR) analyzer enforcing the 4/5ths (80%) rule for EEOC compliance.
  - `CompanyPermissionGuard`: Strict enterprise role-based authorization ensuring isolation of corporate hiring accounts.
  - `ResumeParserService`: Deep content structuring extracting actual project depth and problem-solving agility.

---

## 4. Dual-Gateway Security Protocol

```mermaid
sequenceDiagram
    autonumber
    actor User as User / Applicant / Recruiter
    participant Frontend as Hiredge SPA
    participant CF as Cloudflare Turnstile
    participant Google as Google Identity API
    participant Server as Hiredge Server

    User->>Frontend: Select Portal (Candidate or Recruiter)
    Frontend->>CF: Execute Bot Verification Challenge
    CF-->>Frontend: Turnstile Security Clearance Token
    
    alt Standard Email/Password
        User->>Frontend: Submit Credentials
        Frontend->>Frontend: Client-Side Rate Limit & Sanitize
        Frontend->>Server: Encrypted Payload Transmission
        Server-->>Frontend: Session Clearance Token
    else Google 1-Click OAuth
        User->>Frontend: Click "Sign in with Google"
        Frontend->>Google: Open Authenticated OAuth Popup
        Google-->>Frontend: OAuth Access Token
        Frontend->>Google: Fetch User Profile
        Frontend-->>User: Seamless Session Ingress
    end
```

---

## 5. Security & Confidentiality Framework

1. **Zero Secret Persistence**:
   - Commits are scanned locally (Husky) and in CI (Gitleaks) for accidental inclusion of `.env` files or API secrets.
   - All environment variables are injected dynamically via platform runtime configuration or repository secrets.
2. **Encrypted Communication**:
   - All external endpoints enforce TLS 1.3 / HTTPS.
3. **Session Hardening**:
   - Candidate profiles feature demographic masking to prevent unconscious bias during early review stages.
   - Recruiter accounts require 2-step verification including interactive Captcha and domain-bound work emails.
