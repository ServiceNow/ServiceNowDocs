---
title: Invoice approvals
description: Invoices with the No exceptions found status are eligible for approval.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/invoice-approvals.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [invoice approval, approval rules, rejected invoice]
breadcrumb: [Using Accounts Payable Invoice Processing, Use, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Invoice approvals

Invoices with the No exceptions found status are eligible for approval.

When the status of an invoice changes to No exceptions found, the approval engine checks the invoice against the configured approval rules. It creates approval requests for the approvers that each matching rule identifies, and the status of the invoice changes to Pending approval. After the approvers approve the approval request, the status of the invoice changes to Approved.

## Approval rules

Each approval rule defines the invoices it applies to, who approves, and how the approvals are routed. For more information on the approval rules, see [Approvals for the Accounts Payable Invoicing AI Specialist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/c-ai-specialist-approvals.md).

-   **[Create an approval rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/invoice-approval-rule.md)**  
Create approval rules to ensure that the approval requests are reasonable and fit your organization's budget.
-   **[Monitor an approval plan](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/view-approval-plan.md)**  
Monitor approval plans to understand how the overall approval process is progressing.
-   **[Approve an invoice approval task from Employee Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/approve-invoice-request-ec.md)**  
Review the invoice approval tasks that are assigned to you and approve or reject them.

**Parent Topic:**[Using Accounts Payable Invoice Processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/use-ap-invoice-processing.md)

**Related topics**  


[Invoice ingestion using the AP Invoice API]()

[Rules based engine]()

[Work with invoices]()

[Invoice processing cases]()

[Invoice exceptions]()

[Tolerance Rules and Variances for invoices]()

[View invoice documents in the Source-to-Pay Workspace]()

