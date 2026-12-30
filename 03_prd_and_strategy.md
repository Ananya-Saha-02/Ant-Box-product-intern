# 03. Product Requirements Document and Strategy

# TrustLedger AI

### Evidence-backed invoice verification and exception management

**Product category:** AI-powered accounts payable workflow assistant  
**Target persona:** SMB Finance and Operations Managers  
**Sprint duration:** 4 weeks  
**Engineering capacity:** 1 AI Engineer + 1 Full-Stack Engineer  
**Document type:** Product Requirements Document (PRD)

---

## 1. Executive Summary

TrustLedger AI is an invoice verification and exception management assistant designed for small and mid-sized businesses.

The product helps finance teams verify vendor invoices against purchase orders, goods receipt notes (GRNs), vendor records and other supporting evidence.

The central product problem is not simply extracting information from invoices. It is determining whether the extracted information is supported by the available business records.

Research conversations revealed recurring problems:

- Manually entering invoice details from emails, photographs and paper documents.
- Chasing missing purchase orders, delivery proofs and GRNs.
- Identifying duplicate invoices and incorrect quantities or rates.
- Verifying tax details and vendor information.
- Losing confidence when an automated system produces an incorrect result without explaining why.

One finance executive described the problem clearly:

> "Reading the invoice is the easy part. The difficulty is in exceptions and approvals."

TrustLedger AI addresses this problem through evidence-backed extraction, discrepancy detection and human-controlled approval.

**Product principle: AI should reduce verification effort, not remove human accountability.**

## 2. Problem Definition

### 2.1 The Problem

Traditional invoice processing involves multiple steps:

1. Receiving an invoice from a vendor.
2. Extracting invoice information.
3. Matching it against a purchase order.
4. Confirming that goods or services were received.
5. Checking quantities, rates, taxes and vendor details.
6. Resolving discrepancies.
7. Obtaining approval before payment.

Many existing AI workflows focus heavily on document extraction. However, accurate extraction does not establish that an invoice is correct.

For example:

- An invoice may contain the correct arithmetic but an incorrect quantity.
- A vendor may bill for goods that have not been received.
- The same invoice may be submitted twice.
- The invoice may contain a rate different from the approved purchase order.
- A document may be missing, unclear or inconsistent with another source.

A confident but incorrect recommendation can damage user trust and force finance teams to recheck the entire workflow manually.

### 2.2 Product Opportunity

Build an assistant that makes every important recommendation explainable.

Users should be able to see:

- What the system extracted.
- Which source supports each important value.
- What does not match.
- Why the system is uncertain.
- What evidence is missing.
- What action is recommended.
- Who corrected or approved the invoice.

The system should never treat an AI confidence score as proof that a financial record is correct.

---

## 3. Target Segment

### 3.1 Primary Target Segment

**Finance executives and operations managers in small and mid-sized manufacturing, trading and distribution businesses that regularly process vendor invoices against purchase orders and goods receipt records.**

These teams are a strong initial target because their workflows frequently involve:

- Repetitive invoice verification.
- Purchase order matching.
- Goods receipt confirmation.
- Vendor reconciliation.
- Manual exception handling.
- Approval coordination.

### 3.2 Primary User

**Role:** Finance Executive / Accounts Payable Executive

**Responsibilities:**

- Verify incoming vendor invoices.
- Match invoice details against purchase orders and receipt records.
- Identify discrepancies.
- Coordinate with procurement, stores and vendors.
- Prepare invoices for managerial approval.

**Pain points:**

- Repeated manual data entry.
- Missing supporting documents.
- Incorrect quantities and rates.
- Duplicate or inconsistent invoice submissions.
- Time spent chasing approvals and clarifications.
- Difficulty understanding why an AI recommendation should be trusted.

### 3.3 Secondary User

**Role:** Finance Manager / Business Owner

**Responsibilities:**

- Review exceptions.
- Approve or reject invoices.
- Monitor payment readiness.
- Maintain financial accountability and audit records.

### 3.4 Why Start With This Segment?

The interviews covered different operational environments, including trading, manufacturing and logistics.

The most actionable recurring problem was the effort involved in verifying supporting evidence and resolving exceptions.

The manufacturing and trading workflows provide a particularly clear initial use case because purchase orders, invoices and receipt records can be compared using structured fields.

The initial product will therefore prioritise businesses with a reasonably documented purchase-order-based invoice process.

---

## 4. Job-to-Be-Done (JTBD)

### Primary JTBD

"When I receive a vendor invoice, I want to verify it against the relevant purchase and receipt records, understand any discrepancies and resolve them quickly, so that I can confidently prepare it for approval without manually checking every field."

### Supporting Jobs

1. Extract invoice information without repeatedly typing it.
2. Identify mismatches between invoices and supporting documents.
3. Understand the reason behind every flagged discrepancy.
4. Request or attach missing evidence.
5. Correct AI mistakes without losing the original information.
6. Maintain a clear record of corrections and approvals.

### Desired Outcome

The user should spend less time on repetitive checking and more time handling genuine exceptions.

---

## 5. Product Goals and Non-Goals

### 5.1 Product Goals

- Reduce repetitive manual invoice verification.
- Make system-generated findings explainable through supporting evidence.
- Clearly distinguish extracted information from independently verified information.
- Prioritise invoices that require human attention.
- Preserve human control over financial approval.
- Maintain a traceable record of important actions.

### 5.2 Non-Goals

The first version will not:

- Execute actual vendor payments.
- Replace accounting or ERP software.
- Automatically approve high-value or disputed invoices.
- Provide tax or legal certification.
- Support every possible accounting integration.
- Handle complex international tax compliance.
- Attempt to automate the entire accounts payable department.

These exclusions are deliberate. The first sprint should establish a reliable verification workflow rather than attempt to build a complete financial platform.

---

## 6. Proposed Solution

TrustLedger AI will provide a central workspace where finance teams can upload invoices, compare them with supporting records, review discrepancies and record approval decisions.

The product will use a review-first approach.

### Core Workflow

1. User uploads an invoice.
2. The system extracts important invoice fields.
3. The user attaches or selects supporting documents.
4. The system compares relevant information.
5. Findings are classified by verification status and risk.
6. The user reviews flagged items.
7. The user corrects, rejects or approves the recommendation.
8. The system records the action in an audit history.

**Important:** The prototype uses simulated AI outputs and predefined example cases. These demonstrate the intended workflow and are not evidence of production AI accuracy.

---

## 7. Sprint Scope: Three Core Features

Only three major features will be developed during the four-week sprint.

### Feature 1: Evidence-Backed Invoice Extraction

**Problem addressed:** Manual data entry and uncertainty about where extracted values came from.

**Description:**

The system extracts structured information from uploaded invoices.

Expected fields include:

- Vendor name.
- GSTIN.
- Invoice number.
- Invoice date.
- Due date.
- Purchase order reference.
- Item description.
- Quantity.
- Unit rate.
- Subtotal.
- Tax amounts.
- Total amount.

Each extracted field should be associated with its source location or supporting document wherever available.

**User experience:**

The invoice document and extracted fields should appear together.

Fields that cannot be read confidently should be highlighted rather than silently completed using guesses.

**Acceptance criteria:**

- User can upload or select a sample invoice.
- Extracted fields are displayed in a structured format.
- Unclear fields are visibly flagged.
- Users can inspect the original invoice alongside extracted values.
- The interface distinguishes extracted information from independently verified information.

### Feature 2: Confidence-Based Discrepancy Detection

**Problem addressed:** Users cannot easily identify when system-generated results need checking.

**Description:**

The system compares invoice information with supporting documents and identifies discrepancies.

Initial comparison categories:

- Invoice quantity versus purchase order quantity.
- Invoice rate versus approved rate.
- Invoice total versus expected total.
- Invoice reference versus existing invoice records.
- Invoice details versus goods receipt information.

### 7.2.1 Verification Status Definitions

The following status definitions are used in the product.

| Status | Meaning | Expected action |
|---|---|---|
| Matched | Available evidence agrees across the checks performed | Eligible for normal human review |
| Needs Review | Evidence is incomplete, unclear or uncertain | Human verification required |
| Conflict | Supporting records contain contradictory information | Hold and investigate |
| Resolved | A previously identified issue has been addressed or manually resolved | Review the resolution and supporting evidence |
| Approved | An authorised human has approved the invoice for the next workflow stage | Continue the organisation's approval process |
| Rejected | An authorised human has rejected the invoice | Record the decision and reason |

**Missing evidence is a reason for the Needs Review status, not a separate invoice status in the prototype.**

For example, an invoice with no available GRN should remain in Needs Review because receipt verification cannot be completed.

A missing document must not be treated as evidence that the invoice is correct.

### 7.2.2 Confidence Versus Correctness

A confidence score represents the system's estimated certainty about a particular extraction or interpretation.

It does not establish:

- That the invoice is genuine.
- That the goods were received.
- That the purchase was authorised.
- That the vendor is legitimate.
- That the invoice is free from duplicates.
- That the invoice is safe to approve.

Confidence should therefore be displayed alongside source evidence and verification status.

A high-confidence extraction can still be incorrect.

A field may be extracted with high confidence while the invoice itself conflicts with a purchase order or GRN.

Explicit conflicts and missing required evidence must take priority over confidence scores.

### 7.2.3 Acceptance Criteria

- System identifies quantity and rate mismatches in the demonstration cases.
- Financial differences show their calculation basis.
- Conflicting or missing documents are visibly identified.
- Each flagged result includes a reason.
- The system recommends a next step.
- An invoice with missing required evidence cannot be represented as fully matched.
- A confidence score cannot independently authorise approval.

### 7.2.4 Deterministic Verification Principle

Not every verification task should be delegated to an AI model.

Where the relevant data is structured, exact checks should use deterministic application logic.

Examples include:

- Arithmetic calculations.
- Quantity comparisons.
- Unit-rate comparisons.
- Invoice total calculations.
- Duplicate invoice number checks.
- Exact matching of known purchase order references.

AI may assist with:

- Extracting information from unstructured documents.
- Interpreting unclear descriptions.
- Explaining discrepancies in plain language.
- Suggesting what evidence may be required.

The final comparison should use deterministic rules wherever possible.

This separation reduces the risk of an AI model inventing arithmetic results or inconsistently comparing financial values.

### 7.2.5 Matched Does Not Mean Guaranteed

The Matched status means that the available records agree for the checks actually performed.

It does not guarantee:

- Invoice authenticity.
- Absence of fraud.
- Correctness of every external business record.
- Completion of every possible compliance check.

The interface should communicate the scope of the checks performed rather than imply universal verification.

### Feature 3: Human Review, Correction and Audit History

**Problem addressed:** Users need control over system decisions and a record of what happened.

**Description:**

Users can review findings and:

- Accept a recommendation.
- Correct an extracted field.
- Reject an incorrect recommendation.
- Request missing evidence.
- Mark a discrepancy as resolved.
- Approve or reject the invoice for the next stage of the workflow.

Every meaningful action should be recorded.

**Audit history should contain:**

- Invoice reference.
- Previous value, where applicable.
- Corrected value.
- User action.
- Timestamp.
- Reason for correction or override.
- Final review status.

**Acceptance criteria:**

- Users can edit an incorrect extracted value.
- Users can override a system recommendation.
- The correction or decision updates the invoice status.
- The action appears in the audit history.
- The original system suggestion remains traceable.

---

## 8. Anti-Roadmap: What We Will Not Build

A product team with two engineers and four weeks cannot responsibly build every attractive feature.

The following features are deliberately excluded from the first sprint.

| Feature | Why it is cut |
|---|---|
| Fully autonomous invoice approval and payment execution | High financial risk. Incorrect decisions could cause real monetary loss. The initial product must establish reliable human-reviewed verification first. |
| Full ERP and accounting software integrations | Integrations increase engineering effort and introduce external dependencies. The first version will use sample documents and controlled uploads. |
| Advanced financial analytics and forecasting dashboard | This does not directly solve the immediate problem of invoice verification and exception resolution. |
| Multi-language OCR and comprehensive document-format support | Valuable in the long term, but it expands model, testing and validation requirements. The first sprint will prioritise a narrower supported document workflow. |

These features are not rejected permanently. They are deferred until the core verification workflow demonstrates value and reliability.

---

## 9. AI Failure Matrix

The product must be designed around the possibility that AI will make mistakes.

The following matrix defines the expected product behaviour for four important failure situations.

### Scenario 1: Low Confidence or Unclear Input

**Example:** An invoice scan is partially unreadable. The system cannot confidently identify the GSTIN or invoice amount.

**UX pattern:**

- Highlight unreadable fields.
- Show the original document beside extracted values.
- Display the reason for uncertainty.
- Ask the user to correct the affected fields.
- Prevent uncertain values from being treated as verified.

**Exact microcopy:**

> "We couldn't read this field reliably. Please check the original invoice and confirm the value before continuing."

**Fallback:**

Allow manual correction or request a clearer document upload. Do not invent a replacement value.

**Feedback signal captured:**

- Number of low-confidence fields.
- Percentage of flagged fields corrected by users.
- Frequency of document re-uploads.
- Time required to resolve unclear fields.

### Scenario 2: Conflicting Sources

**Example:** The purchase order specifies 100 units, while the invoice requests payment for 120 units.

**UX pattern:**

Display both values side by side and highlight the difference.

Show:

- Purchase order quantity: 100 units.
- Invoice quantity: 120 units.
- Difference: 20 units.
- Additional subtotal: ₹4,000.
- Additional tax: ₹720.
- Total difference including tax: ₹4,720.

The invoice should be marked as requiring review.

**Exact microcopy:**

> "Quantity mismatch detected. The invoice includes 20 units more than the approved purchase order. We cannot confirm the additional quantity from the available documents. Review the GRN or attach an approved purchase order amendment before proceeding."

**Fallback:**

Hold the invoice for human review. Allow the user to attach a GRN, purchase order amendment or vendor clarification.

Do not assume that the additional quantity was delivered or authorised.

**Feedback signal captured:**

- Number of conflicts detected.
- Percentage of conflicts resolved with additional evidence.
- Number of system mismatch findings dismissed by users.
- Frequency of unresolved conflicts.

### Scenario 3: User Overrides the AI

**Example:** The AI flags an invoice rate as incorrect, but the finance manager knows that a revised rate was approved through an authorised agreement.

**UX pattern:**

Allow the user to override the recommendation.

Require a reason for the override and optionally allow supporting evidence to be attached.

Preserve the original AI finding in the audit history.

**Exact microcopy:**

> "You're overriding the AI recommendation. Please provide a reason or attach supporting evidence. Your decision will be recorded in the audit history."

**Fallback:**

Accept the user's correction while retaining the original recommendation and marking the case as manually reviewed.

The system must not silently replace its original result.

**Feedback signal captured:**

- AI override rate.
- Reasons selected for overrides.
- Percentage of overrides supported by evidence.
- Repeated override patterns for similar invoice cases.

### Scenario 4: High-Stakes or Irreversible Action

**Example:** An invoice is ready for approval, but the next step would authorise a payment above the organisation's approval limit.

**UX pattern:**

- Display a high-risk warning.
- Require an authorised human approver.
- Show the invoice amount and supporting evidence.
- Require explicit confirmation.
- Keep actual payment execution outside the AI workflow.

**Exact microcopy:**

> "Human approval required. This action may result in a financial commitment. TrustLedger AI cannot authorise or execute this payment. Please verify the supporting documents and obtain approval from an authorised person."

**Fallback:**

Block automated approval and route the invoice to an authorised finance manager.

**Feedback signal captured:**

- Number of high-risk actions blocked.
- Number of manual approvals required.
- Incorrect high-risk recommendations.
- Attempts to bypass approval controls.

**Safety principle:** No high-stakes financial action should be executed solely because the AI reports high confidence.

---

## 10. Four-Week Execution Plan

The sprint is designed for one AI Engineer and one Full-Stack Engineer.

| Week | AI Engineer | Full-Stack Engineer | Expected outcome |
|---|---|---|---|
| Week 1 | Define extraction schema and prepare sample AI outputs | Build application structure, dashboard and invoice upload flow | First useful invoice result |
| Week 2 | Implement extraction and confidence classification | Build invoice details and evidence display | Evidence-backed extraction |
| Week 3 | Implement PO/invoice comparison and discrepancy logic | Build review queue, correction and override flow | Working exception management |
| Week 4 | Test failure cases and improve output consistency | Build audit history, polish workflow and deploy | End-to-end prototype |

### Scope Protection

If time becomes constrained, prioritise:

1. Invoice extraction.
2. Quantity and rate discrepancy detection.
3. Human review and correction.
4. Audit history.

Do not sacrifice the review and safety workflow to add cosmetic features.

---

## 11. Product Success Criteria

The first sprint is successful if a reviewer can complete the following workflow:

1. Upload or select a sample invoice and receive a useful result in under two minutes.
2. Inspect a high-confidence case with supporting evidence.
3. Identify a low-confidence or conflicting case.
4. Correct or override a system recommendation.
5. See the resulting decision in the audit history.

These are prototype acceptance criteria, not claims of production performance.

---

## 12. Key Product Trade-offs

### Automation Versus Control

**Decision:** Prioritise human-reviewed recommendations over autonomous financial decisions.

**Reason:** A wrong financial recommendation can have consequences beyond a poor user experience.

### Breadth Versus Depth

**Decision:** Focus on purchase-order-based invoice verification rather than supporting every possible accounts payable workflow.

**Reason:** A narrower workflow is more achievable within the available engineering capacity.

### Confidence Scores Versus Evidence

**Decision:** Show supporting documents and reasons alongside confidence indicators.

**Reason:** A numerical confidence score alone does not tell a finance professional why a recommendation should be trusted.

### AI Versus Deterministic Logic

**Decision:** Use deterministic logic for exact financial comparisons and arithmetic, with AI assisting extraction and interpretation.

**Reason:** Exact calculations should be reproducible and testable. AI-generated explanations should not replace the underlying calculation.

### Speed Versus Reliability

**Decision:** Require additional review when evidence is missing or conflicting.

**Reason:** A slightly slower but explainable process is preferable to a fast and potentially incorrect financial decision.

---

## 13. Risks and Mitigations

| Risk | Potential impact | Mitigation |
|---|---|---|
| Incorrect invoice extraction | Wrong financial data | Highlight uncertain fields and preserve original documents |
| Missing supporting documents | Incorrect approval recommendation | Mark evidence as missing and request it |
| False discrepancy detection | Unnecessary manual work | Explain calculation and allow human override |
| Incorrect confidence classification | User over-trusts AI | Never use confidence alone to authorise financial actions |
| Poor audit history | Difficult investigation and accountability | Record corrections, overrides and approval decisions |
| Inconsistent financial comparisons | Incorrect discrepancy amounts | Use deterministic calculations and compare equivalent financial bases |
| Excessive product scope | Incomplete prototype | Protect the three-feature sprint scope |

---

## 14. Final Product Strategy

TrustLedger AI will compete on **trustworthy invoice verification**, not simply faster invoice reading.

Its initial value proposition is:

> "Verify invoices with evidence, understand discrepancies before approval, and keep every important decision traceable."

The first version will help finance teams move from manually checking every invoice to reviewing the cases that genuinely need attention.

The product will not attempt to eliminate human judgement. It will make human judgement faster, better informed and easier to audit.

**Strategic direction: Evidence first. Exceptions second. Human approval always.**

