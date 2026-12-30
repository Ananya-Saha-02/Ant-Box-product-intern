# TrustLedger AI
### Evidence-backed invoice verification and exception management

**ANTBOX Product Intern Take-Home Assignment**

TrustLedger AI is a prototype of an AI-powered invoice verification assistant designed for SMB finance and operations teams.

The product addresses a key problem in AI workflow adoption: teams lose trust when AI makes confident mistakes, provides insufficient evidence, or takes too long to deliver useful value.

Instead of blindly automating financial decisions, TrustLedger AI helps finance teams identify discrepancies, understand supporting evidence, and retain control over approvals.

## Live Prototype

[**Open TrustLedger AI**](https://vivid-trust-ledger-flow.base44.app)

The prototype uses simulated AI outputs and sample invoice data. It does not connect to a live accounting system or execute payments.

## The Problem

Finance teams often verify invoices by manually comparing invoice details against purchase orders, goods receipt notes, vendor records, and other supporting documents.

This creates several problems:

- Repetitive manual verification.
- Difficulty locating supporting documents.
- Duplicate invoices and quantity or rate discrepancies.
- Limited visibility into why an AI system flagged or accepted a value.
- Loss of trust when AI recommendations are confidently incorrect.

The product focuses on making AI decisions explainable, reviewable, and accountable.

## Target User

**SMB Finance and Operations Managers**

The initial target segment is finance teams in purchase-order-based manufacturing, trading, and distribution businesses.

Their primary need is to verify invoices efficiently while maintaining control over exceptions and financial approvals.

## Core Product Features

### 1. Evidence-backed invoice extraction
Extract invoice information and connect extracted values to their supporting source documents.

### 2. Confidence-based discrepancy detection
Identify inconsistencies between invoices, purchase orders, and goods receipt records. Route uncertain or conflicting cases for human review.

### 3. Human review and audit history
Allow finance users to confirm, correct, override, approve, or reject recommendations while maintaining a record of decisions.

## Prototype Walkthrough

The prototype demonstrates:

1. Dashboard overview of invoice processing.
2. Invoice upload and verification workflow.
3. Invoice details and supporting evidence.
4. High-confidence matched invoice.
5. Low-confidence or conflicting invoice requiring review.
6. Human correction and approval workflow.
7. Audit history and decision records.
8. PDF verification report export.

**Important:** The AI processing is simulated. The prototype demonstrates the intended product experience and decision workflow, not production-grade AI accuracy.

## Assignment Deliverables

| File | Description |
|---|---|
| [01_user_research.md](01_user_research.md) | User interviews, pain points, findings, and invalidated assumptions |
| [02_competitive_teardown.md](02_competitive_teardown.md) | Competitive analysis of ChatGPT and Gemini |
| [03_prd_and_strategy.md](03_prd_and_strategy.md) | Product requirements, prioritisation, trade-offs, and AI failure matrix |
| [04_stretch_analysis_and_rollout.md](04_stretch_analysis_and_rollout.md) | Third competitor teardown, extended failure matrix, and staged rollout |
| [05_metrics_and_experiment.md](05_metrics_and_experiment.md) | Product metrics, AI guardrails, and Shadow Mode experiment |

## Technology and Implementation

- **Prototype platform:** Base44
- **Frontend:** React
- **Application framework:** TanStack Start
- **Data:** Base44 entities and sample invoice records
- **AI behaviour:** Simulated outputs and predetermined verification scenarios

## Key Product Decisions

- Human approval remains mandatory.
- Missing evidence is treated as unverified, not guessed.
- Conflicting information is surfaced instead of silently resolved.
- Users can correct AI outputs and retain an audit trail.
- Autonomous payment execution is excluded from the initial scope.

## Prototype Limitations

This is a product prototype built to demonstrate the proposed workflow.

- AI extraction and discrepancy detection use simulated outputs.
- Uploaded documents are not processed by a production OCR pipeline.
- External ERP and accounting integrations are not implemented.
- Payment execution is not supported.
- Sample records are provided to demonstrate different verification scenarios.

## Repository Structure

```text
antbox-product-intern/
│
├── README.md
├── 01_user_research.md
├── 02_competitive_teardown.md
├── 03_prd_and_strategy.md
├── 04_stretch_analysis_and_rollout.md
├── 05_metrics_and_experiment.md
│
└── assets/
    └── competitor-screenshots/
```

Competitor screenshots should be added to the assets folder when captured. The repository should contain only files and screenshots that actually exist.

---

**Product principle: Evidence first. Exceptions second. Human approval always.**
