# Google Freelance Command Center

> **A proactive, cross-surface AI operating system for independent professionals—unifying Gmail, Calendar, Drive, Meet, Sheets, and Search into one Material Design 3 workspace.**

[![React](https://img.shields.io/badge/React-18+-61DAFB?logo=react&logoColor=black)](https://react.dev/) [![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.x-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/) [![Design System](https://img.shields.io/badge/Design-Material_Design_3-1A73E8?logo=google&logoColor=white)](https://m3.material.io/) [![Author](https://img.shields.io/badge/GitHub-addy2308-181717?logo=github)](https://github.com/addy2308)

---

## Table of Contents

1. [Why This, Why Now](#why-this-why-now)
2. [Functional Overview](#functional-overview)
3. [System Architecture & Diagrams](#system-architecture--diagrams)
4. [Technical Write-Up](#technical-write-up)
5. [Production Migration Path (Google Workspace APIs)](#production-migration-path-google-workspace-apis)
6. [Getting Started](#getting-started)
7. [Author](#author)

---

## Why This, Why Now

### The Fragmented Freelancer Gap

Over **70+ million** freelancers and independent consultants already run their business inside Google's ecosystem: client threads in **Gmail**, meetings in **Calendar & Meet**, contracts and deliverables in **Drive**, invoicing in **Sheets**, and research in **Search**. Yet each surface operates in isolation, forcing solo professionals to lose 6–10 hours every week manually stitching context together, chasing late invoices, and absorbing unbilled scope creep.

### Google's Unfair Advantage

Standalone CRMs fail freelancers because they demand manual data entry. Because Google already hosts the ground-truth communication, scheduling, and document graph, **Google Freelance Command Center** requires zero migration—transforming passive Workspace signals into proactive, one-click client actions.

---

## Functional Overview

The application is organized into **7 core views** and **7 interactive modals**, backed by a live 4-client Workspace simulator (*Acme Corp*, *Lumina Health*, *Northstar Studio*, and *Velvet Coffee Roasters*).

### 1. Command Center (Proactive "Next Best Action" Engine)

* **Prioritized Attention Queue:** Automatically surfaces high-priority cross-surface alerts (e.g., *Overdue Invoice #104*, *Unbilled Scope Creep*, *Tomorrow's Launch Call Prep*, *Out-of-Hours Timezone Conflicts*).
* **Synthesized Context Panel:** Clicking any item aggregates the relevant Gmail thread, next Calendar event, Drive files, and Sheets billing status with one-click actions (**Draft Follow-up Email**, **Meeting Prep Brief**, **Open Drive Folder**, **Launch Client Portal**, **Schedule Reminder**).

### 2. AI Co-Pilot & Radar

* **Automated Scope Creep Detector *(Gmail + Drive + Sheets)*:** Cross-references incoming client email requests against signed SOW PDFs/Docs in Drive, opens a side-by-side clause comparison modal, and drafts a polite Change Order with a rate-card estimate.
* **Live Google Meet Co-Pilot & Auto-SOW Updater *(Meet + Calendar + Drive)*:** Extracts verbal commitments from recent calls and syncs milestones across Workspace while drafting a confirmation recap email.
* **Ghosting & Deal-Momentum Radar *(Gmail + Drive)*:** Compares current client silence against historical reply latency and unopened Drive files to trigger context-aware nudges.
* **True Capacity & Burnout Shield *(Calendar + Drive)*:** Calculates real weekly utilization (`92% booked`), toggles **Defend Deep Work Blocks**, and includes an interactive **Simulate Rush Request** warning with a polite deferral draft.

### 3. Legal & Growth Hub

* **Contract & NDA Red-Flag Scanner *(Gmail + Drive)*:** Flags risky clauses (*Net-60 payment terms*, *unlimited revisions & pre-payment IP transfer*, *broad 5-year non-compete*) with one-click redline email drafts.
* **Automated Testimonial & Case-Study Harvester *(Gmail + Meet + Docs)*:** Captures high client praise, generates a **1-Page Case Study (Google Docs)** preview with Drive metrics, and drafts a portfolio permission request.
* **Async-First Timezone & Handoff Assistant *(Calendar + Gmail)*:** Detects client timezones (`PST`, `EST`, `CET`, `GMT`), flags out-of-hours invites with async Docs handoff drafts, and powers **Smart Schedule Send (9:00 AM Client Time)** inside the email composer.

### 4. Unified Client Workspace & One-Click Live Client Portal

* **Per-Client 360° View:** Consolidates Gmail threads, Calendar events, Search history, Drive files, and Sheets invoices for each client.
* **One-Click Live Client Portal:** Launches a read-only, auto-synced status portal modal showing upcoming milestones, invoice status, and Drive deliverables with a shareable link copy action.

### 5. Finances, Zero-Effort Tax Runway & Profitability

* **Invoice & Payment Tracker *(Sheets + Gmail)*:** Filterable invoice ledger (`All`, `Overdue`, `Pending`, `Paid`) with one-click **Draft Follow-up** and **Mark Paid** actions.
* **Zero-Effort Tax & 90-Day Cash Runway:** Auto-scans deductible Gmail software/hardware receipts and dynamically recalculates the **28% Estimated Tax Set-Aside** and **90-Day Net Cash Runway** in real time whenever an invoice is marked paid.
* **Effective Hourly Rate & "Energy Vampire" Analyzer *(Calendar + Gmail + Sheets)*:** Divides client revenue by total hours (delivery + meetings + email overhead) to expose low-margin accounts (`$52/hr` Energy Vampire) and draft data-backed rate-increase emails.

### 6. Natural-Language Cross-Surface AI Assistant

* **Global Search Bar & Chat Workspace:** Accepts plain-English queries (e.g., *"What do I need to prep for my 2 PM call with Acme?"* or *"Which invoices are overdue?"*) and returns structured, surface-tagged answers synthesized from live application state.

---

## System Architecture & Diagrams

### 1. High-Level Cross-Surface System Architecture

```mermaid
flowchart TB
    subgraph Surfaces["Google Workspace Surfaces (Data Sources)"]
        direction LR
        GM[Gmail<br/>Threads & Receipts]
        CA[Calendar<br/>Events & Timezones]
        DR[Drive<br/>SOWs, Docs & Assets]
        SH[Sheets<br/>Invoices & Rate Cards]
        MT[Meet<br/>Verbal Commitments]
        SR[Search<br/>Client Research]
    end

    subgraph Ingestion["Integration & Sync Layer"]
        OAUTH[OAuth 2.0 Scope Manager<br/>Mock / Live Workspace Connector]
        GRAPH[Client Entity Graph Resolver<br/>Normalized by Client Domain & Contact]
    end

    subgraph Intelligence["Proactive Cross-Surface AI Engine"]
        NBA[Next-Best-Action Ranker]
        SCOPE[Scope Creep & Contract Scanner]
        FIN[Tax Runway & Effective Rate Engine]
        NLU[Natural-Language Synthesis Engine]
    end

    subgraph UI["Material Design 3 Frontend (React + Tailwind CSS)"]
        DASH[Command Center]
        COPILOT[AI Co-Pilot & Radar]
        LEGAL[Legal & Growth Hub]
        CLIENTS[Unified Clients & Live Portal]
        FINUI[Finances & Tax View]
        CHAT[AI Assistant Chat]
    end

    Surfaces --> OAUTH --> GRAPH
    GRAPH --> NBA & SCOPE & FIN & NLU
    NBA --> DASH
    SCOPE --> COPILOT & LEGAL
    FIN --> FINUI
    NLU --> CHAT
    GRAPH --> CLIENTS
```

---

### 2. Cross-Surface Synthesis Flow (Scope Creep Detection Sequence)

```mermaid
sequenceDiagram
    actor Client as Client (Velvet Coffee)
    participant Gmail as Gmail Surface
    participant Drive as Drive Surface (SOW)
    participant Sheets as Sheets Surface (Rate Card)
    participant AI as Cross-Surface AI Engine
    participant UI as Freelance Command Center

    Client->>Gmail: Sends email requesting 3 extra mobile quiz screens
    Gmail->>AI: Streams new message event
    AI->>Drive: Fetches Velvet_Storefront_Agreement.gdoc
    Drive-->>AI: Returns Section 2.1 (Interactive quizzes excluded)
    AI->>Sheets: Looks up freelance hourly rate ($145/hr)
    Sheets-->>AI: Returns estimated 8 hrs = $1,150 add-on
    AI->>UI: Pushes High-Priority "Scope Creep Alert" Card
    UI->>UI: User clicks "Compare SOW Side-by-Side" & "Draft Change Order"
    UI->>Gmail: Smart-schedules Change Order email for 9:00 AM GMT
```

---

### 3. Frontend Component & Reactive State Architecture

```mermaid
flowchart LR
    APP["App Root (GoogleFreelanceCommandCenter.jsx)"]

    subgraph State["Reactive Local State Store"]
        S1[clients & invoices]
        S2[attentionItems]
        S3[meetCommitments & redlinedIds]
        S4[connectedSurfaces & darkMode]
        S5[chatMessages & globalQuery]
    end

    subgraph Derived["Memoized Financial Engine (useMemo)"]
        M1[paidRevenue / overdueAmount / pendingAmount]
        M2[estimatedTaxSetAside = 28% of Paid]
        M3[projectedRunway = Net 90-Day Cash]
    end

    subgraph Modals["Interactive Action Modals (7)"]
        MOD1[Gmail Draft Composer + Smart Schedule Send]
        MOD2[Meeting Prep Brief + Docs Export]
        MOD3[Scope Creep SOW Side-by-Side]
        MOD4[One-Click Live Client Portal]
        MOD5[1-Page Case Study Preview]
        MOD6[Drive Folder & OAuth Sync Modals]
    end

    APP --> State
    S1 --> Derived
    APP --> Modals
```

---

## Technical Write-Up

### Single-File Architecture & Design System

* **Framework & Styling:** Built as a self-contained React functional component (`GoogleFreelanceCommandCenter.jsx`) styled with Tailwind CSS utility classes and `lucide-react` icons.
* **Material Design 3 (MD3) Tokenization:** Uses explicit Light and Dark theme tokens (`#f8f9fa` / `#121316` canvas, `#ffffff` / `#1e1f22` elevated surfaces, `#d3e3fd` / `#004a77` active pill navigation, and Google brand accents `#1a73e8`, `#137333`, `#d93025`).
* **Surface Attribution (`SurfaceChip`):** Every AI card, insight, and assistant response displays color-coded Workspace chips (`Gmail`, `Calendar`, `Drive`, `Sheets`, `Meet`, `Search`) so users always see *why* the AI surfaced an action.

### Reactive Financial & State Layer

* **Real-Time Recalculation:** Marking an invoice as **Paid** mutates the `clients` state tree, automatically triggering `useMemo` hooks to update `paidRevenue`, `overdueAmount`, `estimatedTaxSetAside` (`28%`), and `projectedRunway` across the entire app without a page reload.
* **Stateful Action Tracking:** Sending a follow-up or redline email from the composer modal marks the originating `attentionItems` entry as `Resolved ✓` or appends the contract ID to `redlinedIds`, providing immediate closed-loop feedback.
* **Deterministic Cross-Surface Query Synthesizer:** `synthesizeCrossSurfaceAnswer()` inspects natural-language prompts and dynamically injects live state values (e.g., current overdue totals, tax set-aside, client-specific SOW conflicts, and upcoming meetings) into surface-tagged chat responses.

---

## Production Migration Path (Google Workspace APIs)

To transition this prototype from the simulated local data layer to a production Google Workspace deployment:

| Layer | Prototype Implementation | Production Architecture |
| :--- | :--- | :--- |
| **Authentication** | Simulated OAuth toggle modal | Google Identity Services (OAuth 2.0) with scopes: `gmail.modify`, `calendar.events`, `drive.readonly`, `spreadsheets` |
| **Data Ingestion** | Static initial JSON + React state | Cloud Pub/Sub webhooks (Gmail Push Notifications & Drive Changes API) feeding Firestore |
| **Entity Graph** | Keyed by `clientId` | Automated domain/contact clustering service resolving threads, events, and Drive folders |
| **AI Synthesis** | Deterministic intent router | **Gemini API (Vertex AI)** with Function Calling & RAG over indexed Drive SOWs and Meet transcripts |
| **Client Portals** | In-app read-only modal | Signed, token-scoped Next.js dynamic routes backed by real-time Drive/Sheets snapshots |

---

## Getting Started

### Prerequisites

* Node.js `18+`
* npm or yarn

### Quick Local Setup (Vite + React + Tailwind)

```bash
# 1. Create a new Vite React project
npm create vite@latest google-freelance-command-center -- --template react
cd google-freelance-command-center

# 2. Install dependencies
npm install lucide-react
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p

# 3. Replace src/App.jsx with GoogleFreelanceCommandCenter.jsx
# 4. Run the development server
npm run dev
```

---

## Author

Built and maintained by **[@addy2308](https://github.com/addy2308)**.

*Concept prototype inspired by Google Material Design 3 and Google Workspace.*
