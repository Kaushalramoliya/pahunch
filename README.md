# 🚚 Pahunch – Bolo, aur Delivery Close.

**A Gemini-powered, voice-first agentic workflow automation platform for Indian logistics.**

Pahunch enables delivery drivers to manage deliveries, payments, damaged goods and operational exceptions through natural voice conversations in their preferred language. Powered by Google Gemini, it transforms spoken instructions into validated, multi-step backend operations with real-time dispatcher oversight.

> Speak naturally. Let AI handle the workflow.

---

## 🌟 The Problem

Traditional logistics applications require drivers to navigate multiple screens, fill out forms, manually update delivery records and communicate exceptions to dispatchers.

This creates:
- Time-consuming delivery closures.
- Language and literacy barriers.
- Manual payment reconciliation.
- Delayed damage reporting.
- Operational errors and duplicate entries.
- Increased dispatcher workload.

## 💡 Our Solution

Pahunch introduces a voice-first AI agent that understands natural, multilingual instructions and executes complete logistics workflows.

Drivers can simply speak:

"Sharma Traders ka order deliver ho gaya, 40 cartons... nahi nahi, 38, do damage the. ₹12,000 cash liya, baaki UPI pe bhejo."

Gemini understands the correction, validates the delivery, records cash, generates a simulated UPI payment link, creates a damage claim and requests dispatcher approval when required.

No complicated forms. No repetitive manual entries.

## ✨ Key Features

### 🎙️ Voice-First Interaction
- Natural Hinglish conversations.
- Multilingual support: Hindi, English, Tamil, Kannada and Marathi.
- Real-time voice interaction using Gemini Live.
- Mid-sentence corrections and interruptions.
- Spoken confirmations and read-back.

### 🤖 Agentic Workflow Automation
- Intelligent order and invoice validation.
- Automated delivery closure.
- Cash ledger updates.
- Simulated UPI payment-link generation.
- Automated damage claim creation.
- Duplicate transaction detection.
- Policy-based exception handling.

### 👨‍💼 Human-in-the-Loop
- Real-time dispatcher approval requests.
- Short-payment and damage escalation.
- Approve/reject workflows.
- Agent pause and resume.
- Complete audit trail.

### ↩️ Safety and Accountability
- Spoken transaction confirmation.
- 60-second undo mechanism.
- Transaction-safe reversals.
- Idempotent backend operations.
- Transparent execution history.

### 📊 Dispatcher Dashboard
- Live delivery monitoring.
- Pending approvals.
- Payment reconciliation.
- Damage claim tracking.
- Agent execution timeline.
- Workflow performance and latency metrics.

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Driver Voice Application] --> B[Gemini Live API]
    B --> C[AI Agent Orchestrator]
    C --> D[FastAPI Backend]
    D --> E[Business Logic and Validation]
    E --> F[Delivery Service]
    E --> G[Ledger Service]
    E --> H[UPI Mock Service]
    E --> I[Damage Claims Service]
    E --> J[Approval Service]
    F --> K[(PostgreSQL)]
    G --> K
    H --> K
    I --> K
    J --> K
    J --> L[Dispatcher Dashboard]
    L --> J
    D --> M[Audit Logs and Event Timeline]
```

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| AI Engine | Google Gemini |
| Real-time Voice | Gemini Live API |
| Agent Orchestration | Python ADK |
| Backend | Python, FastAPI |
| Frontend | React, TypeScript |
| Database | PostgreSQL |
| Real-time Communication | WebSockets |
| Cloud Infrastructure | Google Cloud Run |
| File Storage | Google Cloud Storage |
| Event Processing | Google Cloud Pub/Sub |
| Authentication | Firebase Auth |

*The technology stack represents the planned prototype architecture. Individual integrations will be implemented progressively.*

## 🔄 Core Workflow

1. Driver speaks a delivery instruction.
2. Gemini processes the audio and extracts structured information.
3. The agent retrieves order and invoice details.
4. Business rules and delivery quantities are validated.
5. Eligible backend operations are executed.
6. Exceptions trigger dispatcher approval.
7. The agent resumes after approval.
8. The driver receives spoken confirmation.
9. The transaction remains eligible for undo during the 60-second window.
10. All actions are recorded in the dispatcher timeline.

## 🎯 Primary Demonstration Scenario

**Scenario: Sharma Traders Delivery**

Driver reports:
- 38 cartons delivered out of 40.
- 2 cartons damaged.
- ₹12,000 collected in cash.
- Remaining payment requested through UPI.

**Expected outcome:**
- Corrected quantity recognised.
- Invoice validated.
- Cash collection recorded.
- Remaining balance calculated from invoice data.
- Simulated UPI link generated.
- Damage claim created.
- Approval requested when policy requires it.
- Final delivery status communicated through voice.

## 📁 Project Structure

```text
pahunch/
│
├── frontend/
│   ├── driver-app/
│   └── dispatcher-dashboard/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── agents/
│   │   ├── services/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── database/
│   │   └── core/
│   └── tests/
│
├── docs/
│   ├── PRODUCT_REQUIREMENTS.md
│   ├── ARCHITECTURE.md
│   ├── DATABASE_SCHEMA.md
│   ├── API_CONTRACTS.md
│   ├── AGENT_WORKFLOW.md
│   ├── TEST_PLAN.md
│   └── IMPLEMENTATION_STATUS.md
│
├── .env.example
├── .gitignore
└── README.md
```

## 🚀 Development Roadmap

- [ ] Phase 0 – Requirements and architecture.
- [ ] Phase 1 – Driver application and dispatcher UI.
- [ ] Phase 2 – Backend and database.
- [ ] Phase 3 – Gemini Live voice integration.
- [ ] Phase 4 – Agentic delivery automation.
- [ ] Phase 5 – Human-in-the-loop approvals.
- [ ] Phase 6 – Spoken confirmation and undo.
- [ ] Phase 7 – Live timeline and analytics.
- [ ] Phase 8 – Testing and evaluation.
- [ ] Phase 9 – Cloud deployment and final demonstration.

## 📈 Target Performance Metrics

| Metric | Target |
|---|---:|
| Median first spoken reply | Below 800 ms |
| Delivery closure time | Below 30 seconds |
| Deliveries without human intervention | Above 90% |
| Cash reconciliation | Same day |

These are project targets, not yet verified results.

## 🔐 Security and Reliability

- Secure API key management.
- Server-side business rule validation.
- Transaction idempotency.
- Approval-based exception handling.
- Persistent audit records.
- Safe transaction reversal.
- No real payment execution in the prototype.

## 🎯 Project Vision

Pahunch aims to make logistics operations more accessible, efficient and intelligent by replacing complicated manual workflows with natural voice interactions.

We envision a future where every delivery driver can operate complex logistics systems simply by speaking in their own language.

**Pahunch – Bolo, aur delivery close.**

---

**Built by Team BUG BUSTERS** 🚀
