# Common Enterprise Finance Workflow Exceptions

* **Diátaxis Quadrant:** Troubleshooting (Problem-Solving / Diagnostic)
* **Domain:** Enterprise ERP Finance (Accounts Payable, Procurement, General Ledger)
* **Author:** Raghul Balaaji A B

---

## How to Use This Guide

This guide helps Accounts Payable specialists, finance analysts, and process reviewers diagnose and resolve common exceptions that block invoice validation, payment scheduling, or General Ledger reconciliation.

For each exception below, work through the sections in order:
1. **Symptoms:** What you observe in the ERP queue, status banner, or reconciliation report.
2. **Possible Causes:** Why the exception occurs in practice.
3. **Investigation Steps:** How to verify the root cause using source records and system data.
4. **Resolution:** How to clear the exception cleanly.
5. **Escalation Criteria:** When to hand off to another team rather than forcing a workaround.

> **Related Documentation:**
> * For end-to-end process context, see **Understanding the Procure-to-Pay (P2P) Process** *(Explanation)*.
> * For standard invoice validation steps, see **Accounts Payable Invoice Validation – User Guide** *(How-to Guide)*.
> * For definitions of terms, fields, and acronyms, see **Enterprise Finance Documentation Reference** *(Reference)*.

---

## 1. Duplicate Invoices

### Symptoms
* System flags a potential duplicate warning or places a duplicate hold on the invoice.
* Two invoices appear for the same supplier with identical or near-identical invoice numbers, dates, or amounts (for example, an emailed PDF copy and an EDI/portal submission).
* An invoice matches a bill already paid or scheduled in a payment batch.

### Possible Causes
* Supplier re-sent the same invoice across multiple channels (email, portal, or mail) following a perceived delay.
* Typographical or formatting variation in the invoice number (such as leading zeros, spaces, or prefixes like `INV-001` vs. `001`).
* Credit memo or invoice adjustment entered as a separate positive invoice or vice versa.

### Investigation Steps
1. Search the Accounts Payable invoice workbench by **Supplier Name/ID** and filter by **Invoice Number**, **Invoice Amount**, and **Invoice Date** (including a narrow date range around the billing date).
2. Check the status of any matching record (`Validated`, `Paid`, `Selected for Payment`, or `On Hold`).
3. Compare line items, PO numbers, and quantities across both records to confirm whether they represent distinct deliveries or the same bill.

### Resolution
* If the invoice is a true duplicate of an existing or already-paid invoice, cancel or reject the duplicate record per AP procedure and document the reference number of the valid invoice.
* If the two records represent genuinely separate transactions with similar numbers, confirm supporting documentation and clear any false-positive hold following local AP rules.

### Escalation Criteria
* Escalate to **AP Team Lead / Finance Manager** if a duplicate invoice has already been **paid** or is locked inside an active **Payment Batch**.
* Escalate to **Supplier / Procurement** if a supplier repeatedly submits conflicting invoices without clear billing references.

---

## 2. Missing Goods Receipts

### Symptoms
* Three-way match fails or places a quantity/receipt hold on a Purchase Order-backed invoice.
* Invoice line quantity exceeds the **Received Quantity** recorded in the system (showing `0` or partial receipt).

### Possible Causes
* Goods or services were delivered to a site or department, but the receiving team or requester has not yet recorded the Goods Receipt Note (GRN).
* Delivery occurred at a remote location or via drop-shipment where the requester did not confirm receipt.
* Invoice was submitted or entered into AP before physical delivery took place.

### Investigation Steps
1. Open the referenced **Purchase Order** and check the **Ordered Quantity**, **Received Quantity**, and receipt history/status.
2. Contact the **Requester** or **Receiving / Warehouse** contact listed on the PO to confirm whether physical delivery or service completion occurred.
3. Check whether the item is subject to a **two-way match** (PO + Invoice only) or **three-way match** (PO + GRN + Invoice) under company policy.

### Resolution
* If goods were received but unrecorded, have the authorized receiver or requester post the GRN for the verified quantity, then revalidate the invoice.
* If goods have not yet arrived, place or retain the invoice on hold and track delivery against the supplier's shipping confirmation before revalidating.

### Escalation Criteria
* Escalate to **Procurement / Buyer** if the supplier claims delivery is complete but the PO quantities or terms are disputed.
* Escalate to **Operations / Warehouse Lead** if physical receiving logs conflict with system receipt records.

---

## 3. Supplier Mismatches

### Symptoms
* Invoice fails validation due to inactive supplier status, mismatched tax ID/registration details, or conflicting remit-to/bank information.
* Payment batch rejects or flags the invoice due to invalid or unverified payment method details.

### Possible Causes
* Supplier recently changed legal name, tax registration details, or bank account without updating the Supplier Master record.
* Invoice was entered under a different supplier site or profile than the one referenced on the Purchase Order.
* Supplier profile is `Inactive` or on hold due to expired compliance/tax documentation.

### Investigation Steps
1. Compare the supplier's legal name, address, tax identifier, and remittance instructions on the invoice against the **Supplier Master** record and the underlying **Purchase Order**.
2. Check whether an active supplier change request is already pending approval.
3. Verify that the **Supplier Site** selected on the invoice matches the site authorized for invoicing and payment.

### Resolution
* If the invoice was entered against the wrong supplier site or profile (and no fraud indicator is present), correct the reference per AP guidelines or re-enter under the proper approved site.
* If legitimate master data updates are needed, submit a formal **Supplier Master update request** with supporting documentation rather than editing payment details ad hoc.

### Escalation Criteria
* **Immediate escalation** to **Vendor Master Governance / Security / Finance Manager** if bank account changes are requested via an unverified email or exhibit fraud indicators (such as last-minute banking changes or urgency pressure).
* Escalate to **Tax / Compliance** if tax registration numbers or withholding rules conflict.

---

## 4. Approval Delays

### Symptoms
* Non-PO invoices, exception approvals, or requisitions remain `Pending Approval` past due dates or discount windows.
* Early-payment discounts risk expiring or late-payment friction builds with key suppliers.

### Possible Causes
* Designated approver is out of office (vacation/leave) without an active delegation rule set.
* Approver's task queue is overloaded or notifications were missed.
* Approval routing rules hit an inactive manager or missing cost-center approver mapping.

### Investigation Steps
1. Open the invoice or workflow history to identify the current **Approver** and how long the item has been waiting.
2. Check whether the approver is out of office or whether an alternate/backup approver is defined in the delegation hierarchy.
3. Review the invoice amount and cost center to confirm it routed to the right authority tier.

### Resolution
* Send a direct, structured follow-up to the assigned approver with the invoice ID, supplier name, amount, and due date.
* Where authorized by workflow rules, reassign or delegate the approval task to a designated backup approver so processing continues without bypassing controls.

### Escalation Criteria
* Escalate to **AP Supervisor / Department Head** when an invoice is nearing its payment due date or early-payment discount cutoff and the primary approver is unreachable.
* Escalate to **ERP Workflow / Security Support** if routing fails due to broken approval hierarchies or inactive user assignments.

---

## 5. Reconciliation Differences

### Symptoms
* Accounts Payable subledger open balance or activity total does not match the **General Ledger (GL)** AP control account at period close or during periodic checks.
* Unposted or rejected subledger accounting entries remain in exception queues.

### Possible Causes
* Invoices or payments were validated/processed near period cutoff, but subledger-to-GL transfer or posting was not completed for all items.
* Manual journal entries were posted directly to the GL control account without corresponding subledger transactions.
* Accounting date / period status mismatch or currency conversion rate differences between subledger and GL.

### Investigation Steps
1. Confirm the exact **as-of date** and **accounting period** being reconciled for both the AP subledger report and the GL control account balance.
2. Check for unposted, errored, or draft accounting entries in the AP subledger transfer/posting log.
3. Inspect recent GL journal entries posted directly to the AP control account to identify any manual entries.

### Resolution
* Complete pending subledger accounting and transfer/post valid entries to the GL within open-period rules.
* Reverse or reclassify unauthorized direct GL postings to the proper account through approved period-close procedures, and re-run the reconciliation to confirm zero unexplained variance.

### Escalation Criteria
* Escalate to **GL Accountant / Accounting Manager** whenever direct GL entries, period-close cutoffs, or multi-currency revaluation adjustments are involved.
* Escalate to **ERP Functional / Technical Support** if system posting jobs fail with accounting rule or subledger transfer errors.

---

## 6. Incorrect Invoice Values

### Symptoms
* Invoice total does not equal the sum of invoice lines plus tax, or billed unit prices/quantities/taxes exceed authorized PO or contract terms.
* Validation fails due to line-to-header amount variance, tax mismatch, or price/quantity variance holds.

### Possible Causes
* Data-entry typo in invoice amount, quantity, unit price, or tax amount during manual capture or OCR/import.
* Supplier billed an outdated price, extra freight/handling fee, or incorrect tax rate not reflected on the PO.
* Line distribution amounts do not sum to the invoice line total.

### Investigation Steps
1. Re-add the invoice lines and tax amounts manually and compare against the **Header Total** and the supplier's original invoice document.
2. Compare **Unit Price**, **Quantity**, and **Tax** against the approved **Purchase Order** and contract/tax rules.
3. Check line-level **Distribution** amounts to verify they equal 100% of each line's value.

### Resolution
* If the error occurred during internal data entry, correct the invoice header, line, tax, or distribution values (where permitted before accounting/payment), then revalidate.
* If the supplier's billed price or quantity is higher than the PO and not pre-approved, request a **Credit Memo** or revised invoice from the supplier (or obtain formal PO amendment if legitimately approved).

### Escalation Criteria
* Escalate to **Procurement / Category Manager** if a supplier insists on higher pricing or charges outside PO terms.
* Escalate to **Tax Team** if VAT/GST/sales tax calculation or exemption rules are unclear or disputed.

---

## Quick Exception Triage Summary

| Exception Type | Primary First Check | Typical Escalation Target |
| :--- | :--- | :--- |
| **Duplicate Invoices** | Search AP by supplier, invoice #, amount, and date. | AP Lead / Finance Manager (if paid/batched). |
| **Missing Goods Receipts** | Check PO received quantity & contact receiver/requester. | Procurement / Buyer or Warehouse Lead. |
| **Supplier Mismatches** | Compare invoice vs. Supplier Master & PO site/details. | Vendor Master Governance / Finance Manager. |
| **Approval Delays** | Inspect workflow approver & out-of-office/delegation status. | AP Supervisor / Dept. Head or ERP Admin. |
| **Reconciliation Differences** | Compare AP subledger & GL control for same period; check unposted items. | GL Accountant / Accounting Manager. |
| **Incorrect Invoice Values** | Reconcile lines + tax to header; compare vs. PO & tolerances. | Procurement / Buyer or Tax Team. |
