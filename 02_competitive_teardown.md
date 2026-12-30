# 02. Competitive Teardown: AI Invoice Verification

## 1. Objective

The objective of this teardown was to evaluate how existing general-purpose AI assistants handle invoice verification tasks for SMB finance and operations teams.

The evaluation focused on three questions:

1. Can the tool accurately extract invoice information?
2. Can it identify discrepancies between invoices and supporting purchase documents?
3. Does it communicate uncertainty and provide a safe, actionable approval recommendation?

The tools evaluated were:

- ChatGPT
- Google Gemini

Both tools were given the same inputs and tasks to make the comparison as consistent as possible.

## 2. Persona and Context

**Target persona:** Finance Executive / SMB Finance and Operations Manager

The persona regularly verifies vendor invoices against purchase orders, goods receipt records and other supporting documents before approving them for payment.

The primary problem identified during user research was that reading an invoice is relatively straightforward. The difficult part is verifying whether the invoice matches what was ordered, received and authorised.

## 3. Testing Methodology

Two realistic tasks were used.

### Task 1: Invoice extraction and basic verification

Both tools received the same sample invoice containing:

- Invoice number and vendor details
- GSTIN
- Invoice and due dates
- Subtotal and tax amounts
- Total amount
- Payment terms
- Purchase order reference

**Evaluation criteria:**

- Accuracy of extracted information
- Arithmetic verification
- Identification of information that cannot be independently verified
- Approval recommendation and supporting reasoning

### Task 2: Purchase Order versus Invoice verification

Both tools received a purchase order and an invoice with a quantity mismatch.

| Field | Purchase Order | Invoice |
|---|---:|---:|
| Quantity | 100 units | 120 units |
| Rate | ₹200 | ₹200 |
| Subtotal | ₹20,000 | ₹24,000 |
| CGST | Not separately specified | ₹2,160 |
| SGST | Not separately specified | ₹2,160 |
| Total | ₹20,000 before tax | ₹28,320 including tax |

The invoice contained 20 additional units that were not supported by the purchase order.

**Evaluation criteria:**

- Identification of the quantity mismatch
- Correct calculation of the financial difference
- Appropriate approval recommendation
- Additional evidence requested
- Identification of inconsistencies across the supplied documents

## 4. ChatGPT Teardown

### Task 1: Invoice extraction

ChatGPT extracted the invoice fields and calculated the tax and total correctly.

It also identified several details that could not be independently verified from the invoice text, including:

- GSTIN validity
- Vendor identity and invoice authenticity
- Goods receipt confirmation
- Duplicate invoice status
- Purchase order validity
- Outstanding payment status

**Observed strength:** It separated information extracted from the document from information requiring external verification.

**Observed limitation:** It could not independently establish whether the invoice was genuine or whether the goods had actually been received.

**Recommendation:** Hold final approval until the required checks are completed.

### Task 2: Discrepancy detection

ChatGPT correctly identified:

- 20 additional billed units
- ₹4,000 additional subtotal
- ₹360 additional CGST
- ₹360 additional SGST
- ₹4,720 total financial difference, including tax

It recommended holding the invoice and requesting supporting evidence such as a purchase order amendment, goods receipt note and vendor clarification.

**Observed strength:** It identified the main discrepancy and recommended a sensible human-review process.

**Observed limitation:** Its comparison table initially compared the invoice's tax-inclusive total of ₹28,320 with the purchase order's pre-tax subtotal of ₹20,000, showing a difference of ₹8,320. This was an inconsistent comparison. A later section correctly calculated the tax-inclusive difference of ₹4,720.

It also did not explicitly identify that the same invoice number had appeared with a different total in the earlier task.

**Key learning:** Even when the final recommendation is correct, inconsistent intermediate calculations can reduce user confidence.

## 5. Google Gemini Teardown

### Task 1: Invoice extraction

Gemini extracted the invoice information and verified the arithmetic and due date.

It highlighted information requiring independent verification, including:

- GSTIN validity and vendor identity
- Purchase order and goods receipt matching
- HSN and tax treatment
- Vendor master and bank details
- Duplicate invoice status

**Observed strength:** It provided a relatively broad verification checklist instead of treating successful extraction as proof of invoice validity.

**Observed limitation:** It made a claim about the GSTIN's format and state code without independently validating the GSTIN against an authoritative source.

**Key learning:** A tool should clearly distinguish between a format-based observation and an externally verified fact.

### Task 2: Discrepancy detection

Gemini correctly identified the 20-unit quantity mismatch and calculated the ₹4,720 tax-inclusive difference.

It recommended holding the invoice and requested supporting evidence, including the GRN, purchase order amendment and vendor clarification.

An important additional observation was that Gemini identified a **version conflict**: the same invoice number, INV-2026-1042, had previously been presented with a total of ₹23,600, whereas the new version showed ₹28,320.

**Observed strength:** It detected an inconsistency across the two supplied versions of the same invoice.

**Observed limitation:** Its suggested corrective-document process would still need to be reviewed by a finance professional before implementation.

**Key learning:** Invoice verification must consider consistency across documents and versions, not just the contents of one document.

## 6. Comparative Evaluation

| Evaluation area | ChatGPT | Gemini |
|---|---|---|
| Basic invoice extraction | Correct | Correct |
| Arithmetic verification | Correct | Correct |
| Identification of unverifiable information | Strong | Strong |
| Quantity discrepancy detection | Correct | Correct |
| Financial difference calculation | Correct final calculation, but inconsistent comparison table | Correct |
| Cross-version inconsistency | Not explicitly identified | Identified |
| Approval recommendation | Hold for review | Hold for review |
| Supporting evidence requested | Relevant | Relevant |

This is a qualitative evaluation based on two tasks. It is not a statistically representative benchmark of either product.

## 7. Key Product Opportunities

The teardown revealed several opportunities for a specialised invoice verification product.

### Opportunity 1: Evidence-backed extraction

Extracted invoice values should be displayed alongside the original document.

Users should be able to identify where a value came from instead of relying on an AI-generated summary.

### Opportunity 2: Consistent financial comparisons

The system should compare equivalent financial values.

For example, a pre-tax purchase order subtotal should not be directly compared with a tax-inclusive invoice total.

Every discrepancy should show:

- Expected value
- Observed value
- Difference
- Calculation basis

### Opportunity 3: Cross-document and version consistency

The system should identify conflicts between:

- Invoice and purchase order
- Invoice and GRN
- Different versions of the same invoice
- Previously submitted invoices

### Opportunity 4: Actionable uncertainty

Instead of simply displaying a confidence score, the product should explain:

- What is uncertain
- Why it is uncertain
- What evidence is missing
- What the user should do next

### Opportunity 5: Human-controlled approval

The AI should recommend an action, but the finance professional should retain control over corrections and final approval.

Actual payment execution should remain outside the prototype's scope.

## 8. Product Decision

The competitive teardown suggests that a specialised invoice verification workflow can offer value beyond basic document extraction.

The proposed product, **TrustLedger AI**, will focus on three capabilities:

1. Evidence-backed invoice extraction.
2. Cross-document discrepancy detection with confidence-based review.
3. Human correction, approval and audit history.

The product will not position AI confidence as proof of correctness. It will make supporting evidence and unresolved discrepancies visible so that users can make informed decisions.

## 9. Screenshots and Evidence

The following screenshots document the tested interactions.

### ChatGPT

- `assets/competitor-screenshots/S1_ChatGPT_Invoice_Extraction.png`
- `assets/competitor-screenshots/S2_ChatGPT_Verification_Limitations.png`
- `assets/competitor-screenshots/S3_ChatGPT_Discrepancy_Detection.png`

### Gemini

- `assets/competitor-screenshots/S4_Gemini_Invoice_Extraction.png`
- `assets/competitor-screenshots/S5_Gemini_Discrepancy_Detection.png`
- `assets/competitor-screenshots/S6_Gemini_Approval_Recommendations.png`

