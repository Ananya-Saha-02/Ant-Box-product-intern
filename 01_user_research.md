# 01. User Research – TrustLedger AI

## 1. Research Objective

The objective of this research was to understand how finance and operations professionals currently handle invoice processing, verification and payment approvals.

The research focused on identifying:
- Time-consuming manual activities.
- Common invoice discrepancies and operational errors.
- Existing verification methods.
- Experience with AI-assisted workflows.
- Factors influencing trust in AI-generated financial recommendations.
- The role of human oversight in financial decisions.

The findings will inform the design of TrustLedger AI, an evidence-backed invoice verification and exception management copilot.

## 2. Research Methodology

**Research approach:** Qualitative, semi-structured interviews.

**Number of respondents:** 3

**Target participants:** Professionals involved in accounting, accounts payable, vendor management and operational invoice approvals.

**Interview format:** Individual interviews using a common set of 15 questions.

**Research focus:** Existing workflows, operational challenges, AI usage and trust requirements.

The respondents were anonymised as P1, P2 and P3 to protect their identities.

## 3. Respondent Profiles

| ID | Professional Role | Organisation Type | Primary Responsibilities |
|---|---|---|---|
| P1 | Accountant | Small trading firm | Purchase entries, GST returns, TDS and bank reconciliation |
| P2 | Finance Executive | Mid-sized manufacturing company | Accounts payable, invoice verification, vendor reconciliation and payment scheduling |
| P3 | Operations Manager | Logistics company | Dispatch operations, transporter management, vendor bills and service verification |

The respondents represent three different operational environments with distinct invoice-processing requirements.

## 4. Interview Findings

### P1 – Accountant at a Small Trading Firm

**Current workflow**

The respondent handles approximately 20–30 invoices daily. Invoices arrive through WhatsApp, email and physical paper documents.

The workflow involves:
1. Receiving vendor invoices.
2. Checking whether goods have been received.
3. Entering invoice information into Tally.
4. Matching invoice information with GSTR-2B.
5. Forwarding invoices to the business owner for payment.

**Key pain points**
- Manual entry of invoice information.
- Blurred invoice photographs.
- Delayed receipt of vendor invoices.
- Incorrect GSTIN and tax information.
- Duplicate bills and quantity mismatches.

**AI usage**

Uses ChatGPT for drafting vendor emails and generating Excel formulas but does not currently use AI for accounting entries.

**Important quotations**

> "I trust it if it shows which field it read and from where. I distrust it if it guesses on a blurred bill without saying so."

> "I would check every result again, and then it saves me no time."

> "Our bills are not neat PDFs. Some are handwritten, stamped, folded or partly in a local language."

**Key observation**

The respondent values source-level evidence and transparency. Invoice extraction alone is insufficient if the system cannot communicate uncertainty.

### P2 – Finance Executive at a Mid-Sized Manufacturer

**Current workflow**

The respondent works in accounts payable and handles approximately 300 invoices per month across the team.

The process involves a three-way match between:
- Purchase Order (PO).
- Goods Receipt Note (GRN).
- Vendor invoice.

After verification, invoices are forwarded for managerial approval and included in the weekly payment run.

**Key pain points**
- Delays caused by missing goods receipt records.
- Price and quantity mismatches.
- Duplicate invoices arriving through different channels.
- Incorrect TDS treatment.
- Manual resolution of exceptions.

**AI usage**

Uses OCR software for invoice extraction and an AI assistant for summaries and emails. Financial figures are still manually verified.

**Important quotations**

> "Reasons for each recommendation, an audit trail and clear flags for uncertainty. A bare 'approve' is not enough."

> "Trust would drop sharply. I would want to know why it happened and see it fixed before relying on it."

> "Reading the invoice is the easy part. The difficulty is in exceptions and approvals."

**Key observation**

The respondent highlights exception management as a major challenge. Reliable invoice processing requires comparison with supporting documents and visibility into approval decisions.

### P3 – Operations Manager at a Logistics Company

**Current workflow**

The respondent manages transporters, local vendors and operational expenses.

The workflow involves:
1. Receiving vendor bills.
2. Collecting proof of delivery.
3. Verifying that the service was completed.
4. Checking agreed rates and additional charges.
5. Forwarding verified bills to accounts for payment.

**Key pain points**
- Supporting documents distributed across WhatsApp and physical records.
- Difficulty locating proof of delivery.
- Unapproved additional charges.
- Outdated vendor rates.
- Missing signatures.

**AI usage**

Uses AI tools for drafting messages and preparing simple reports but not for invoice verification.

**Important quotations**

> "It must check the bill against the delivery proof, not just read the bill."

> "It does not know what was agreed on a phone call."

> "Much of the work is relationships and verbal agreements, and people will not fill long forms."

**Key observation**

Invoice verification depends on operational context, not merely information printed on an invoice. Supporting evidence and simple review interfaces are important.

## 5. Consolidated Pain Points

| Pain Point | P1 | P2 | P3 |
|---|---|---|---|
| Manual verification | Yes | Yes | Yes |
| Missing or poor-quality documents | Yes | Yes | Yes |
| Invoice discrepancies | Yes | Yes | Yes |
| Supporting document verification | GST records | PO and GRN | Delivery proof |
| Duplicate invoice risk | Yes | Yes | Not explicitly reported |
| Need for human approval | Yes | Yes | Yes |
| Need for evidence-backed recommendations | Yes | Yes | Yes |

### Major research observations

**1. Manual verification remains significant.**

All three respondents described manual involvement in their existing workflows.

**2. Supporting evidence is essential.**

Users need more than extracted invoice information. They need to verify it against relevant business records.

**3. AI uncertainty must be communicated.**

Respondents expressed concern about AI confidently presenting incorrect information.

**4. Human approval remains important.**

All three respondents preferred AI recommendations with human oversight rather than unrestricted automated approval.

**5. Real-world information is fragmented.**

Documents may be handwritten, incomplete, distributed across communication channels or dependent on verbal agreements.

## 6. Assumptions Invalidated

| Initial Assumption | Research Observation | Product Direction Change |
|---|---|---|
| Invoice extraction is the primary problem | P2 and P3 highlighted supporting-document matching and exception resolution as major challenges | Expand the product beyond OCR into evidence-backed verification |
| A high AI confidence score is sufficient to establish trust | Respondents wanted source evidence, explanations and human approval | Provide transparent evidence, discrepancy explanations and human-controlled decisions |

These findings suggest that trust depends on the entire verification workflow rather than extraction accuracy alone.

## 7. Product Implications

Based on the interviews, the following product requirements emerge:

1. **Evidence-backed extraction:** Every extracted invoice field should be traceable to its source.
2. **Discrepancy detection:** The system should identify mismatches between invoices and available supporting records.
3. **Uncertainty handling:** Poor-quality or incomplete inputs should be flagged rather than silently guessed.
4. **Human-in-the-loop approval:** Users should retain control over important financial decisions.
5. **Auditability:** Corrections, recommendations and approval decisions should be recorded.
6. **Simple interaction:** The product should minimise unnecessary forms and manual data entry.

## 8. Research Limitations

This research involved three respondents from different operational environments.

The sample is small and cannot represent the entire SMB finance and operations market.

The respondents also have different levels of exposure to AI-based financial tools.

Further usability testing and broader research would be required before making claims about market-wide adoption or product effectiveness.

## 9. Conclusion

The interviews indicate that the challenge in AI-assisted invoice processing extends beyond extracting information accurately.

Finance and operations professionals need to understand how recommendations are generated, verify supporting evidence, identify exceptions and retain control over consequential decisions.

These findings support exploring TrustLedger AI as an evidence-backed invoice verification and exception management copilot rather than a basic invoice extraction tool.
