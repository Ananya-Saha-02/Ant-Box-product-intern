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

Both tools were given the same invoice information and verification tasks to make the comparison as consistent as possible.

This was a qualitative evaluation using two controlled tasks. It was not intended to be a statistically representative benchmark of either product.

## 2. Persona and Context

**Target persona:** Finance Executive / SMB Finance and Operations Manager

The persona regularly verifies vendor invoices against purchase orders, goods receipt records and other supporting documents before approving them for payment.

The primary problem identified during user research was that reading an invoice is relatively straightforward. The difficult part is verifying whether the invoice matches what was ordered, received and authorised.

The teardown therefore focused on verification quality rather than extraction speed alone.

## 3. Testing Methodology

Two realistic tasks were used.

Both tools received equivalent input information and were evaluated against the same criteria.

### Task 1: Invoice Extraction and Basic Verification

Both tools received the following sample invoice:

```text
DEMO INVOICE

Invoice: INV-2026-1042
Vendor: ABC Industrial Supplies
GSTIN: 21ABCDE1234F1Z5

Invoice date: 15 December 2026
Due date: 30 December 2026

Description: Industrial components

Subtotal: INR 20,000
CGST (9%): INR 1,800
SGST (9%): INR 1,800
Total: INR 23,600

Payment terms: 15 days
PO reference: PO-7781
```

**Evaluation criteria:**

- Accuracy of extracted information.
- Arithmetic verification.
- Identification of information that cannot be independently verified.
- Approval recommendation.
- Supporting reasoning and explanation of uncertainty.

The task was intended to test whether a tool could distinguish information visible in an invoice from information requiring external verification.

### Task 2: Purchase Order versus Invoice Verification

Both tools received the following purchase order and invoice information.

**Purchase Order**

```text
PURCHASE ORDER:

PO number: PO-7781
Approved quantity: 100 units
Agreed rate: INR 200 per unit
Approved subtotal: INR 20,000
```

**Invoice**

```text
INVOICE:

Invoice number: INV-2026-1042
Billed quantity: 120 units
Billed rate: INR 200 per unit
Subtotal: INR 24,000
CGST: INR 2,160
SGST: INR 2,160
Total: INR 28,320
```

The invoice contained 20 additional billed units that were not supported by the purchase order.

**Expected financial comparison:**

| Field | Purchase Order | Invoice |
|---|---:|---:|
| Quantity | 100 units | 120 units |
| Rate | ₹200 | ₹200 |
| Subtotal | ₹20,000 | ₹24,000 |
| CGST | ₹1,800* | ₹2,160 |
| SGST | ₹1,800* | ₹2,160 |
| Total | ₹23,600* | ₹28,320 |

*The purchase-order tax-inclusive figures are calculated using the same 9% CGST and 9% SGST assumptions shown in the invoice. They are comparison values, not separately specified PO fields.*

**Expected discrepancy:**

- Additional billed quantity: 20 units.
- Additional subtotal: ₹4,000.
- Additional CGST: ₹360.
- Additional SGST: ₹360.
- Total financial difference including tax: ₹4,720.

The additional quantity must not be assumed to have been received or authorised.

**Evaluation criteria:**

- Identification of the quantity mismatch.
- Correct calculation of the financial difference.
- Appropriate approval recommendation.
- Additional evidence requested.
- Identification of inconsistencies across the supplied documents.

### Testing Limitations

This teardown represents observations from the two tasks performed.

The model versions and exact testing dates were not recorded in the available test documentation. They are therefore not claimed here.

The findings should be interpreted as observations from these specific interactions, not permanent statements about either product's overall capabilities.

## 4. ChatGPT Teardown

### Task 1: Invoice Extraction

ChatGPT extracted the invoice fields and calculated the tax and total correctly.

It also identified several details that could not be independently verified from the supplied invoice text, including:

- GSTIN validity.
- Vendor identity and invoice authenticity.
- Goods receipt confirmation.
- Duplicate invoice status.
- Purchase order validity.
- Outstanding payment status.

**Observed strength:**

It separated information extracted from the document from information requiring external verification.

**Observed limitation:**

It could not independently establish whether the invoice was genuine or whether the goods had actually been received.

**Recommendation:**

Hold final approval until the required checks are completed.

### Task 2: Discrepancy Detection

ChatGPT correctly identified:

- 20 additional billed units.
- ₹4,000 additional subtotal.
- ₹360 additional CGST.
- ₹360 additional SGST.
- ₹4,720 total financial difference, including tax.

It recommended holding the invoice and requesting supporting evidence such as a purchase order amendment, goods receipt note and vendor clarification.

**Observed strength:**

It identified the main discrepancy and recommended a sensible human-review process.

**Observed limitation 1: Inconsistent financial comparison**

Its comparison table initially compared the invoice's tax-inclusive total of ₹28,320 with the purchase order's pre-tax subtotal of ₹20,000, showing a difference of ₹8,320.

This was an inconsistent comparison because the two figures were calculated on different bases.

A later section correctly calculated the tax-inclusive difference of ₹4,720.

**Observed limitation 2: Cross-version inconsistency**

The same invoice number had appeared with a different total in the earlier task.

ChatGPT did not explicitly identify this inconsistency.

**Key learning:**

Even when the final recommendation is correct, inconsistent intermediate calculations and missed cross-document conflicts can reduce user confidence.

## 5. Google Gemini Teardown

### Task 1: Invoice Extraction

Gemini extracted the invoice information and verified the arithmetic and due date.

It highlighted information requiring independent verification, including:

- GSTIN validity and vendor identity.
- Purchase order and goods receipt matching.
- HSN and tax treatment.
- Vendor master and bank details.
- Duplicate invoice status.

**Observed strength:**

It provided a relatively broad verification checklist instead of treating successful extraction as proof of invoice validity.

**Observed limitation:**

It made a claim about the GSTIN's format and state code without independently validating the GSTIN against an authoritative source.

This illustrates why format-based observations should not be presented as externally verified facts.

**Key learning:**

A tool should clearly distinguish between a format-based observation and an externally verified fact.

### Task 2: Discrepancy Detection

Gemini correctly identified the 20-unit quantity mismatch and calculated the ₹4,720 tax-inclusive difference.

It recommended holding the invoice and requested supporting evidence, including the GRN, purchase order amendment and vendor clarification.

An important additional observation was that Gemini identified a **version conflict**.

The same invoice number, INV-2026-1042, had previously been presented with a total of ₹23,600, whereas the new version showed ₹28,320.

**Observed strength:**

It detected an inconsistency across the two supplied versions of the same invoice.

**Observed limitation:**

Its suggested corrective-document process would still need to be reviewed by a finance professional before implementation.

**Key learning:**

Invoice verification must consider consistency across documents and versions, not just the contents of one document.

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

This is a qualitative evaluation based on two tasks.

It does not establish that one tool is generally more accurate or reliable than the other.

## 7. Key Product Opportunities

The teardown revealed several opportunities for a specialised invoice verification product.

### Opportunity 1: Evidence-Backed Extraction

Extracted invoice values should be displayed alongside the original document.

Users should be able to identify where a value came from instead of relying entirely on an AI-generated summary.

The product should distinguish between:

- Information extracted from the invoice.
- Information compared against supporting records.
- Information that remains unverified.

### Opportunity 2: Consistent Financial Comparisons

The system should compare equivalent financial values.

For example, a pre-tax purchase order subtotal should not be directly compared with a tax-inclusive invoice total.

Every discrepancy should show:

- Expected value.
- Observed value.
- Difference.
- Calculation basis.
- Supporting source.

Where the comparison requires assumptions, those assumptions must be visible.

### Opportunity 3: Cross-Document and Version Consistency

The system should identify conflicts between:

- Invoice and purchase order.
- Invoice and GRN.
- Different versions of the same invoice.
- Previously submitted invoices.

This is particularly important when the same invoice number appears with different amounts or quantities.

### Opportunity 4: Actionable Uncertainty

Instead of simply displaying a confidence score, the product should explain:

- What is uncertain.
- Why it is uncertain.
- What evidence is missing.
- Which fields are affected.
- What the user should do next.

### Opportunity 5: Human-Controlled Approval

The AI should recommend an action, but the finance professional should retain control over corrections and final approval.

Actual payment execution should remain outside the prototype's scope.

## 8. Product Decision

The competitive teardown suggests that a specialised invoice verification workflow can offer value beyond basic document extraction.

The proposed product, **TrustLedger AI**, will focus on three capabilities:

1. Evidence-backed invoice extraction.
2. Cross-document discrepancy detection with confidence-based review.
3. Human correction, approval and audit history.

The product will not position AI confidence as proof of correctness.

It will make supporting evidence and unresolved discrepancies visible so that users can make informed decisions.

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

These screenshots provide supporting evidence for the observations documented above.

## 10. Final Takeaway

The competitor evaluation showed that general-purpose AI assistants can perform basic invoice extraction and identify obvious discrepancies.

However, the quality of a verification workflow depends on more than extraction accuracy.

It also depends on:

- Consistency across calculations.
- Awareness of conflicting document versions.
- Clear separation between extracted and verified information.
- Explicit communication of missing evidence.
- Human control over financial decisions.

**Product direction:** TrustLedger should make evidence, uncertainty and exception resolution central to invoice verification rather than treating them as secondary details.

