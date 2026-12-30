# 05. Metrics and Experiment Plan

## 1. Product Measurement Philosophy

TrustLedger AI should not measure success by how many invoices its AI processes or how quickly it extracts information.

The product's purpose is to help finance teams complete invoice reviews with better evidence, fewer undetected errors and appropriate human oversight.

Therefore, success must reflect both operational value and trustworthiness.

All targets below are proposed pilot targets. They are not observed results or established product benchmarks.

## 2. North Star Metric

**Evidence-Backed Invoice Review Completion Rate**

The percentage of invoices entering TrustLedger that receive:

- An evidence-backed verification review.
- A recorded human disposition, such as approved, rejected or returned for clarification.

**Formula:**

\[
\frac{\text{Completed evidence-backed reviews}}
{\text{Total invoices submitted for review}}
\times 100
\]

**Why this metric?**

A high number of extracted invoices does not necessarily mean users trust the product.

An invoice is only considered successfully processed when the relevant evidence has been reviewed and a human decision has been recorded.

This metric connects product value to actual completion of the finance workflow.

An invoice should not count as evidence-backed merely because a confidence score is displayed. Required source evidence and the review outcome must be available.

## 3. Supporting Product Metrics

### A. Activation Metric

**Metric:** Percentage of new teams that complete their first invoice review within two minutes of starting onboarding.

**Proposed target:** At least 80%.

**Measurement:**

Track the time between a new team's first product interaction and completion of its first invoice review.

A completed review means the user has reached a meaningful review outcome, not merely opened an invoice or viewed extracted fields.

**Reason:**

Finance users should experience useful value quickly without needing extensive setup or training.

### B. Week 3 Retention

**Metric:** Percentage of activated pilot teams that complete at least one invoice review during Week 3.

**Proposed target:** At least 60%.

**Measurement:**

Track active pilot teams that perform a meaningful review action during the third week after activation.

A meaningful action includes:

- Completing a review.
- Correcting an extracted field.
- Resolving an exception.
- Recording an approval or rejection.

Simply logging in or opening the dashboard does not count as meaningful activity.

**Reason:**

The original problem is that teams stop using AI tools by Week 3.

Retention during this period directly tests whether TrustLedger provides sustained value.

---

## 4. AI Guardrail Metrics

Product adoption is not sufficient if the AI is confidently making mistakes.

Two guardrail metrics will be monitored.

### A. Silent Critical Error Rate

**Definition:**

Percentage of critical AI errors that are not flagged for human review and are discovered during subsequent audit.

**Formula:**

\[
\frac{\text{Critical errors not flagged by AI}}
{\text{Total critical errors identified during audit}}
\times 100
\]

**Proposed target:** Below 1%, with zero high-severity errors incorrectly presented as safe to approve.

**Examples of critical errors:**

- Incorrect invoice total.
- Duplicate invoice not detected.
- Incorrect billed quantity accepted despite a PO mismatch.
- Incorrect tax calculation presented as verified.

**Ground-Truth Method:**

The AI's outputs should be compared against independently reviewed invoice evidence.

The review should use relevant original records, including:

- Original invoice.
- Purchase order.
- Goods receipt note.
- Vendor records, where applicable.
- Other authorised supporting documents relevant to the specific check.

A qualified or authorised finance professional should review disputed cases before classifying them as AI errors or correct outcomes.

The human review should not simply accept the AI's recommendation as the correct answer. It must independently inspect the relevant evidence.

**Zero-Denominator Handling:**

If the audit identifies no critical errors, the denominator in the formula is zero.

In that situation, the Silent Critical Error Rate should be reported as **N/A**, not 0%.

The report should also state:

- Number of invoices audited.
- Number of critical errors identified.
- Number of missed critical errors.
- Audit coverage and any limitations.

A zero observed error count is useful information, but it does not mean the error rate has been proven to be zero.

**Why it matters:**

A system that confidently misses important errors can cause more harm than a system that admits uncertainty.

### B. Evidence Coverage

**Definition:**

Percentage of required extracted or flagged fields that have a traceable source reference.

**Formula:**

\[
\frac{\text{Required fields with source evidence}}
{\text{Total required fields reviewed}}
\times 100
\]

**Proposed target:** At least 95%.

**Examples of evidence:**

- Invoice number linked to the original invoice.
- Billed quantity linked to the invoice and compared with the PO.
- Received quantity linked to the GRN.
- Tax amount linked to the invoice calculation.

**Why it matters:**

Users should be able to understand where an AI-generated value came from.

Missing evidence must result in an unverified status, not an invented value.

Evidence coverage measures traceability. It does not independently establish that the underlying source document is authentic or correct.

---

## 5. Additional Statistical Safety Metric

The Silent Critical Error Rate measures missed critical errors among the critical errors discovered during an audit.

For rollout sample-size reasoning, a separate invoice-level metric is required.

**Invoice-Level Silent Critical Error Incidence**

**Definition:**

Percentage of audited invoices containing at least one critical error that the system failed to flag.

**Formula:**

\[
\frac{\text{Audited invoices containing at least one missed critical error}}
{\text{Total audited invoices}}
\times 100
\]

This metric uses invoices as the unit of analysis.

For example, if one invoice contains multiple missed critical errors, it counts once in the numerator for this invoice-level metric.

The individual missed errors still count separately in the Silent Critical Error Rate.

The distinction matters because the rule of three applies to observed failure incidence across independent cases, not directly to the proportion of individual errors missed.

If zero affected invoices are observed in approximately 300 independent audited invoice cases, the approximate upper 95% confidence bound for the true invoice-level incidence is 1%.

This is a statistical approximation, not proof that the system is safe across all possible invoice types.

---

## 6. Experiment: Shadow Mode to Assisted Review

### Stage 1: Shadow Mode

**Objective:** Evaluate AI accuracy without allowing AI recommendations to influence financial decisions.

During Shadow Mode:

- AI processes invoice information in the background.
- Its predictions and discrepancy flags are recorded.
- Finance employees continue their existing manual review process.
- Human decisions are compared with AI outputs.
- Critical errors and missed discrepancies are recorded.
- AI recommendations do not approve invoices or trigger payments.

**Hypothesis:**

If the AI can identify invoice discrepancies consistently against independently verified records, it can reduce repetitive checking in a future assisted workflow.

### Stage 2: Assisted Review

The product moves to Assisted Review only after the Shadow Mode decision criteria are met.

During Assisted Review:

- AI presents extracted values and supporting evidence.
- Discrepancies are highlighted.
- Low-confidence cases are routed to human review.
- Finance users can correct or override AI outputs.
- Human decisions are recorded in the audit history.
- Management retains final approval authority.

Autonomous payment execution remains outside the product scope.

---

## 7. Ship-or-Kill Decision Rule

**Decision window:** Two weeks of Shadow Mode testing.

**Minimum pilot requirement:** 100 invoice cases across at least three pilot teams.

The following conditions must all be satisfied before moving to Assisted Review.

| Metric | Required threshold |
|---|---|
| Silent critical error rate | Below 1% |
| High-severity incorrect pass/approval recommendations | Zero |
| Evidence coverage | At least 95% |
| Pilot volume | At least 100 invoice cases |
| Pilot participation | At least 3 teams |

### Ship Rule

Move to Assisted Review only if every threshold is satisfied.

The team must also review the invoice-level silent critical error incidence and confirm that the audit sample is adequate for the intended decision.

### Kill / Hold Rule

If any threshold is missed:

- Do not expand AI-assisted recommendations.
- Identify the source of failure.
- Improve extraction, evidence linking or discrepancy detection.
- Repeat Shadow Mode testing before reconsidering the transition.

A high-severity error results in an immediate hold, even if the other metrics meet their targets.

### Interpretation of the 100-Invoice Gate

The 100-invoice pilot is an operational decision gate.

It is not sufficient statistical evidence to establish that the true invoice-level silent critical error incidence is below 1%.

The larger 300-case reference in the rollout strategy provides an approximate statistical benchmark when zero failures are observed in independent cases.

The team should not claim a statistically established error rate based solely on the initial 100-case pilot.

---

## 8. Limitations and Assumptions

- The proposed targets are initial product hypotheses, not validated benchmarks.
- A 100-invoice pilot is an operational decision gate, not sufficient statistical proof of safety across every invoice type.
- Pilot results should be segmented by invoice complexity, document quality and exception type.
- Human review outcomes must be audited consistently to avoid treating incorrect human decisions as ground truth.
- Critical error definitions and severity levels must be agreed before the pilot begins.
- Multiple near-identical invoices should not automatically be treated as fully independent statistical observations.
- If no critical errors are identified, the Silent Critical Error Rate should be reported as N/A rather than 0%.
- No automatic payment approval is included in the initial product.
- The current prototype uses simulated outputs and does not provide measured production AI accuracy.

---

## 9. Final Product Principle

Trust should be earned through consistent, verifiable performance.

TrustLedger AI should not attempt to eliminate human involvement from finance operations.

It should reduce repetitive verification work while making exceptions, uncertainty and supporting evidence easier to understand.

**The product succeeds when finance teams spend less time checking everything manually and more time reviewing the cases that genuinely need their attention.**

