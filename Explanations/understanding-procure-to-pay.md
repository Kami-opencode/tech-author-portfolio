```markdown
# Understanding the Procure-to-Pay (P2P) Process

* **Diátaxis Quadrant:** Explanation
* **Domain:** Enterprise ERP Finance
* **Author:** Raghul Balaaji A B

---

## Process Overview

The **Procure-to-Pay (P2P)** process is the end-to-end operational and financial workflow that connects a business's purchasing needs with supplier fulfillment and financial settlement. Rather than functioning as an isolated accounting activity, P2P bridges operational procurement (requesting and receiving goods or services) with financial accounting (verifying liabilities, disbursing funds, and updating the General Ledger).

In an Enterprise Resource Planning (ERP) environment—such as Oracle Fusion Cloud ERP—P2P integrates **Procurement**, **Inventory/Receiving**, **Accounts Payable (AP)**, **Cash Management**, and the **General Ledger (GL)** into a single auditable data flow.

> **Related Documentation:**
> * To execute invoice verification step by step, see **Accounts Payable Invoice Validation – User Guide** *(How-to Guide)*.
> * For exact field and module definitions, see **Enterprise Finance Documentation Reference** *(Reference)*.
> * To resolve blocked invoices or matching failures, see **Common Enterprise Finance Workflow Exceptions** *(Troubleshooting)*.

## Business Objectives

A structured P2P workflow achieves four core organizational objectives:

1. **Spend Control:** Ensures purchases are authorized against approved budgets before financial commitments are made to external suppliers.
2. **Liability Accuracy:** Confirms that the organization records obligations only for goods actually ordered and received in acceptable condition.
3. **Working Capital Optimization:** Aligns supplier payment timing with negotiated credit terms to preserve cash liquidity while avoiding late-payment penalties.
4. **Auditability and Compliance:** Maintains a traceable digital audit trail from initial request through final bank disbursement.

## End-to-End P2P Workflow

The P2P lifecycle progresses through seven sequential stages:

```text
[1. Purchase Requisition] 
          │
          ▼
[2. Purchase Order (PO)] ──────► Sent to Supplier
          │
          ▼
[3. Goods / Service Receipt] ──► Logged by Receiving / Requester
          │
          ▼
[4. Supplier Invoice Capture] ─► Entered or Imported into AP
          │
          ▼
[5. Three-Way Matching & Validation]
          │
          ▼
[6. Payment Disbursement] ─────► Executed via Cash Management / Bank
          │
          ▼
[7. General Ledger Posting] ───► Period-End Reconciliation

```

1. **Purchase Requisition (PR):** An internal department identifies a business need and submits a formal request specifying item descriptions, quantities, estimated costs, and cost-center accounting codes.
2. **Purchase Order (PO) Creation:** Once the requisition passes budget and managerial approval, Procurement converts it into a legally binding Purchase Order and issues it to an approved supplier.
3. **Goods or Service Receipt:** Upon delivery, the warehouse or requesting department inspects the items and records a Goods Receipt Note (GRN) in the ERP system to confirm quantity and quality.
4. **Supplier Invoice Capture:** The supplier submits an invoice referencing the PO number. Accounts Payable records the invoice header and line details in the AP subledger.
5. **Invoice Validation and Matching:** The ERP system validates tax calculations, supplier status, and accounting distributions, and performs automated matching (comparing the PO, GRN, and Invoice).
6. **Payment Disbursement:** Validated, unheld invoices scheduled for their due date are grouped into a payment batch, approved for disbursement, and settled via electronic transfer (EFT/ACH/wire) or check.
7. **General Ledger Posting and Reconciliation:** Accounting entries generated across receiving, invoicing, and payment are transferred to the General Ledger, where AP subledger balances are reconciled against GL control accounts.

## Process Actors and Responsibilities

| Actor / Role | Primary Responsibilities | Key ERP Module |
| --- | --- | --- |
| **Requester** | Identifies operational need, creates the Purchase Requisition, and confirms service delivery. | Self-Service Procurement |
| **Department Approver** | Reviews requisition business justification, cost-center coding, and budget availability. | Procurement / Approvals |
| **Buyer / Procurement Specialist** | Validates supplier selection, negotiates terms, and converts approved requisitions into Purchase Orders. | Purchasing |
| **Receiving Clerk** | Inspects physical deliveries against the PO and records Goods Receipt quantities. | Receiving / Inventory |
| **Accounts Payable (AP) Specialist** | Captures supplier invoices, investigates matching holds, and prepares validated invoices for payment. | Accounts Payable |
| **Treasury / Payment Approver** | Reviews proposed payment batches, verifies cash availability, and authorizes fund disbursement. | Cash Management / Payments |
| **General Ledger (GL) Accountant** | Reviews subledger-to-GL transfers, clears accrual accounts, and performs period-end reconciliation. | General Ledger |

## Inputs and Outputs by Stage

| Stage | Primary Inputs | Primary Outputs |
| --- | --- | --- |
| **Requisitioning** | Departmental requirement, budget allocation, item catalog/specification. | Approved Purchase Requisition (PR). |
| **Ordering** | Approved PR, active supplier master record, negotiated pricing and payment terms. | Dispatched Purchase Order (PO); encumbrance/commitment entry. |
| **Receiving** | Supplier packing slip, physical goods/services, open PO reference. | Goods Receipt Note (GRN); receipt accrual accounting entry. |
| **Invoicing & Validation** | Supplier invoice, PO data, GRN data, tax rules. | Validated AP Invoice (or documented Hold); AP liability entry. |
| **Payment & Accounting** | Due validated invoices, supplier bank details, payment run criteria. | Payment instruction file, remittance advice, posted GL journal entries. |

## Internal Controls in P2P

Enterprise finance systems typically enforce preventive and detective controls to mitigate fraud, duplicate disbursements, and misstatement:

* **Segregation of Duties (SoD):** System security roles generally prevent the same user from creating a supplier, approving a Purchase Order, confirming receipt of goods, and releasing a payment.
* **Approved Supplier Master Governance:** Invoices cannot be processed unless the supplier record has passed tax, compliance, and banking verification.
* **Three-Way Matching:** Automated comparison across three independent documents before payment eligibility:
* **Purchase Order:** Verifies *what was ordered* and at *what price*.
* **Goods Receipt:** Verifies *what was physically received*.
* **Supplier Invoice:** Verifies *what is being billed*.


* **Tolerance Thresholds:** Configurable percentage or amount tolerances allow minor rounding or freight variances to pass while placing strict holds on material price or quantity discrepancies.
* **Duplicate Invoice Detection:** Automated checks block invoices that share an identical supplier ID, invoice number, and invoice date or amount.

## Common Process Exceptions

When real-world transactions deviate from expected rules, the ERP places a **Hold** on the invoice, halting payment until resolved:

* **Price Variance Hold:** The unit price billed on the invoice exceeds the unit price agreed upon on the Purchase Order beyond allowed tolerance.
* **Quantity Variance Hold:** The billed quantity exceeds the quantity recorded on the Goods Receipt (or no receipt has been logged yet).
* **Missing PO Reference:** A non-PO invoice arrives without prior procurement authorization, requiring manual coding and exception approval.
* **Supplier Data Mismatch:** Supplier banking details or tax registration numbers on the invoice conflict with the validated Supplier Master record.

*(For step-by-step diagnosis and resolution procedures, see **Common Enterprise Finance Workflow Exceptions**.)*

## Glossary of Core P2P Terms

| Term | Definition |
| --- | --- |
| **Accrual Accounting (Receipt Accrual)** | Recognizing an expense and corresponding liability when goods are received, prior to receiving the supplier's formal invoice. |
| **Accounts Payable (AP) Subledger** | The detailed subsidiary ledger tracking individual supplier invoices, credit memos, holds, and payments before summarization in the General Ledger. |
| **Encumbrance** | A budget reservation recorded when a Purchase Requisition or Purchase Order is approved, preventing funds from being double-committed. |
| **Goods Receipt Note (GRN)** | A system record confirming that ordered items were delivered in acceptable condition and matching the Purchase Order specification. |
| **Invoice Hold** | A system-applied or manual restriction that prevents an invoice from being selected for payment until an exception is resolved. |
| **Three-Way Match** | The verification control comparing quantities and unit prices across the Purchase Order, Goods Receipt, and Supplier Invoice. |

## Frequently Asked Questions (FAQs)

**1. Why can't Accounts Payable pay an invoice immediately once it arrives?**
Paying an unverified invoice exposes the company to overbilling, paying for undelivered goods, or paying fraudulent requests. Validation and three-way matching help ensure that the liability is legitimate and authorized before cash leaves the organization.

**2. What is the difference between two-way matching and three-way matching?**
*Two-way matching* compares only the Purchase Order and the Supplier Invoice (typically used for routine services or subscriptions where no physical warehouse receipt is generated). *Three-way matching* adds the Goods Receipt Note to verify physical delivery before payment.

**3. How does P2P affect the General Ledger if an invoice arrives in the next accounting period?**
When a Goods Receipt is recorded in Period 1, the system posts a receipt accrual (debiting Expense/Asset, crediting Uninvoiced Receipts Accrual). When the invoice is validated in Period 2, the accrual is cleared and transferred to the Accounts Payable liability account, helping ensure expenses are recognized in the period the goods were received.

```

```
