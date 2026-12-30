

# TrustLedger AI

### Evidence-backed invoice verification and exception management

**ANTBOX Product Intern Take-Home Assignment**

TrustLedger AI is a prototype of an AI-assisted invoice verification and exception management workflow for SMB finance and operations teams.

The product is designed around a simple principle:

> Evidence first. Exceptions second. Human approval always.

## Live Prototype

**[Open TrustLedger AI Prototype](https://vivid-trust-ledger-flow.base44.app)**

The prototype demonstrates an invoice review workflow with sample records, supporting evidence, discrepancy flags, human corrections and audit history.

It is publicly accessible for demonstration.

## Problem

Finance teams do more than read invoices.

They must verify whether the billed quantities, rates, taxes and totals are supported by purchase orders, goods receipt notes and other business records.

An AI tool can extract invoice fields correctly and still make an unsafe recommendation if it overlooks missing evidence or a discrepancy.

TrustLedger AI addresses three problems:

1. Invoice information is manually extracted and checked.
2. Users struggle to understand discrepancies and uncertainty.
3. Incorrect AI recommendations can damage trust and force users to repeat the entire verification process manually.

## Target User

**Primary persona:** Finance Executive / Accounts Payable Executive in a small or mid-sized manufacturing, trading or distribution business.

**Secondary persona:** Finance Manager / Business Owner responsible for reviewing exceptions and approving invoices.

The initial workflow focuses on businesses that regularly match vendor invoices against purchase orders and goods receipt records.

## Core Features

### 1. Evidence-Backed Invoice Extraction

- Structured invoice information.
- Original invoice visibility.
- Source-backed fields.
- Unclear or uncertain information highlighted.

### 2. Discrepancy Detection

- Purchase order versus invoice comparison.
- Quantity and rate mismatch detection.
- Financial difference calculations.
- Missing and conflicting evidence identification.
- Actionable review recommendations.

### 3. Human Review and Audit History

- Review and correct extracted information.
- Override system recommendations.
- Resolve discrepancies.
- Approve or reject invoices for the next workflow stage.
- Maintain a traceable history of user actions.

## Prototype Walkthrough

The prototype provides the following main areas:

1. **Dashboard:** Overview of invoice activity and review status.
2. **Invoice List:** Access to available invoice records.
3. **Review Queue:** Identify invoices requiring attention.
4. **Invoice Details:** Inspect extracted fields, supporting evidence and discrepancies.
5. **Audit History:** Review recorded actions and decisions.
6. **Upload Flow:** Add an invoice and supporting documents through the demonstration workflow.

The demonstration includes different invoice scenarios, including matched records, missing or uncertain information and quantity conflicts.

## Important Prototype Limitations

The prototype demonstrates the intended product experience, not a production-ready AI verification engine.

- AI extraction and verification outputs are simulated using predefined demonstration cases.
- The prototype does not establish real-world OCR or AI accuracy.
- It does not execute vendor payments.
- It does not provide live accounting or ERP integrations.
- Its demonstration records should not be treated as real financial records.
- Public demonstration access is intended for evaluation, not for storing confidential business invoices.

The product concept and proposed production workflow are documented separately from the capabilities implemented in the prototype.

## Assignment Deliverables

The following documents contain the research, competitive evaluation, product strategy, rollout analysis and metrics.

| File | Description |
|---|---|
| [01_user_research.md](./01_user_research.md) | User research, interview findings, pain points and invalidated assumptions |
| [02_competitive_teardown.md](./02_competitive_teardown.md) | ChatGPT and Gemini evaluation using invoice extraction and discrepancy detection tasks |
| [03_prd_and_strategy.md](./03_prd_and_strategy.md) | Product requirements, target segment, feature scope, failure matrix and four-week execution plan |
| [04_stretch_analysis_and_rollout.md](./04_stretch_analysis_and_rollout.md) | Third competitor analysis, extended failure cases, statistical reasoning and staged rollout strategy |
| [05_metrics_and_experiment.md](./05_metrics_and_experiment.md) | North Star metric, activation, retention, AI guardrails and Shadow Mode ship-or-kill experiment |

## Key Product Decisions

### Evidence over confidence

A confidence score is not proof that an invoice is correct.

The system should show the evidence behind extracted information and clearly identify unresolved conflicts.

### Human approval over autonomous payment

The initial product keeps financial approval under human control.

Autonomous payment execution is outside the prototype scope.

### Deterministic checks for exact comparisons

Arithmetic, quantity comparisons, rate comparisons and duplicate checks should use deterministic application logic wherever possible.

AI should assist with extraction, interpretation and explanation rather than replace exact validation.

### Focused scope over excessive automation

The first version focuses on invoice verification and exception resolution rather than attempting to replace an entire accounts payable platform.

## Technology and Implementation

**Prototype platform:** Base44

**Product concept:** AI-assisted invoice verification and exception management.

The prototype uses predefined demonstration records and simulated verification outputs to make the core workflow reviewable.

## Repository Structure

```text
Ant-Box-product-intern/
│
├── README.md
│
├── 01_user_research.md
├── 02_competitive_teardown.md
├── 03_prd_and_strategy.md
├── 04_stretch_analysis_and_rollout.md
├── 05_metrics_and_experiment.md
│
└── assets/
    └── competitor-screenshots/
        ├── S1_ChatGPT_Invoice_Extraction.png
        ├── S2_ChatGPT_Verification_Limitations.png
        ├── S3_ChatGPT_Discrepancy_Detection.png
        ├── S4_Gemini_Invoice_Extraction.png
        ├── S5_Gemini_Discrepancy_Detection.png
        └── S6_Gemini_Approval_Recommendations.png
```

## Final Product Principle

TrustLedger AI is designed to reduce repetitive invoice verification work without hiding uncertainty or removing human accountability.

The goal is not to make users trust AI blindly.

The goal is to give them enough evidence to know when they can rely on a recommendation, when they need to investigate, and when they should override it.

