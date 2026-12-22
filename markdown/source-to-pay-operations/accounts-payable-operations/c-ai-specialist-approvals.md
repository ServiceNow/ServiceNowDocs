---
title: Approvals for the Accounts Payable Invoicing AI Specialist
description: The Accounts Payable Invoicing AI Specialist sends each invoice for approval. When an invoice is rejected, it applies the approver's corrections to the invoice.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/c-ai-specialist-approvals.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: concept
last_updated: "2026-12-03"
reading_time_minutes: 3
keywords: [invoice approval, rejected invoice, correction task, manual review task]
breadcrumb: [Use, LUX Workspace for Accounts Payable Operations, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Approvals for the Accounts Payable Invoicing AI Specialist

The Accounts Payable Invoicing AI Specialist sends each invoice for approval. When an invoice is rejected, it applies the approver's corrections to the invoice.

The Approval stage follows the Exceptions stage. When the status of an invoice that the Accounts Payable Invoicing AI Specialist processes changes to No exceptions found, the Accounts Payable Invoicing AI Specialist starts the approval engine. The approval engine checks the invoice against the configured approval rules and creates approval requests for the approvers that each matching rule identifies. The status of the invoice changes to Pending approval. After the approvers approve the approval request, the status of the invoice changes to Approved.

## What the approver sees

In the LUX Workspace for Accounts Payable Operations, while the approval is pending, the progress bar on the case page shows the Approval stage as in progress, and the case header shows **Approval pending since**. The recommended action asks the approver to review the invoice lines and documents, and then to approve or reject the invoice.

\[Omitted image "case-approval-pending.png"\] Alt text: Invoice case INVC0001178 in the Approval stage, with the recommended action to approve or reject the invoice, a summary, and the Reject and Approve buttons.

-   When the approver selects **Approve**, the status of the invoice changes to Approved.
-   When the approver selects **Reject**, the approver adds a comment that explains what needs to change, and the status of the invoice changes to Rejected.

Other users see the case in view-only mode. The recommended action names the approver who must act, for example `Waiting on Paula Smith to approve or reject`. The summary states that only that approver can approve or reject the invoice. The invoice lines are marked **View only**.

\[Omitted image "case-approval-pending-since.png"\] Alt text: Invoice case INVC0001177 in the Approval stage, with Approval pending since 28 Oct 2026 in the header and the recommended action Waiting on Paula Smith to approve or reject.

## What happens after a rejection

The Accounts Payable Invoicing AI Specialist reads the approver's comment and decides the next step.

|Approver's comment|What happens|
|------------------|------------|
|The comment doesn't say what to change.|A clarification task is assigned to the approver. The approver closes the task with a more detailed comment, and the Accounts Payable Invoicing AI Specialist evaluates the original comment and the new comment together.|
|The Accounts Payable Invoicing AI Specialist can't correct the invoice itself.|A manual review task asks the AP specialist to correct the invoice and complete the task,|

\[Omitted image "case-correction-found-by-ai.png"\] Alt text: Review correction found by AI task with the rejection comment, the approver's clarification, a proposed legal entity of UK at 92 percent confidence, and the Approve and apply button.

\[Omitted image "case-rejected-manual-correction.png"\] Alt text: Review rejected invoice task stating that the AI could not apply the approver's corrections, with the rejection comment and the Cancel invoice button.

## Example: a rejection with a clear comment

An approver rejects an invoice with the comment `Legal entity should be UK not US`. The Accounts Payable Invoicing AI Specialist proposes UK as the legal entity with a confidence of 92 percent and creates the **Review correction found by AI** task. The AP specialist reviews the proposed value and selects **Approve and apply**. The value is applied to the invoice, the invoice returns to the Received status, and the Accounts Payable Invoicing AI Specialist runs the determination rules again on the changed fields.

