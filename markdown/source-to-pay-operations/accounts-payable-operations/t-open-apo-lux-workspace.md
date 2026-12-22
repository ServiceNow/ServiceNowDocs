---
title: Open the LUX Workspace for Accounts Payable Operations
description: Open the LUX Workspace for Accounts Payable Operations from the application navigator to see the invoice cases that need your review.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/t-open-apo-lux-workspace.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 2
keywords: [Lux workspace, open workspace, navigate, Top priorities]
breadcrumb: [Configure, LUX Workspace for Accounts Payable Operations, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Open the LUX Workspace for Accounts Payable Operations

Open the LUX Workspace for Accounts Payable Operations from the application navigator to see the invoice cases that need your review.

## Before you begin

The Accounts Payable Invoicing AI Specialist must be installed and activated. For more information, see [Activate the Accounts Payable Invoicing AI Specialist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/t-activate-ap-invoicing-ai-specialist.md).

Role required: sn\_ap\_apm.accounts\_payable\_specialist, sn\_ap\_cm.agent, or sn\_ap\_cm.task\_owner

## Procedure

1.  Navigate to **All** &gt; **Accounts Payable Operations** &gt; **Lux Workspace for Accounts Payable Operations**.

    To find the module quickly, enter `Lux` in the application navigator filter. The workspace opens in a separate browser tab. You can also open it directly at `https://*instance-name*.service-now.com/aiux/apo-lux/home`.

    \[Omitted image "apo-lux-nav-module.png"\] Alt text: The All menu filtered by Lux

2.  On the home page, review the invoice cases in the **Top priorities** widget.

    The home page has the following widgets:

    -   **Top priorities**: The invoice cases that need your review, ranked by priority. If no cases need your review, the widget states that nothing needs review.
    -   **My workload**: The number of cases that need your review, by type or by deadline. Types include split and classification, extraction, exceptions, approval, rejection, and ERP.
    -   **Invoices processed**: The invoices that the Accounts Payable Invoicing AI Specialist processed in the last 24 hours, 7 days, or 30 days.
    For more information, see [LUX Workspace for Accounts Payable Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/acct-payable-operations-lux-home-page.md).

3.  To work on an invoice case, select it in the **Top priorities** widget.

    To find a case that isn't in the widget, search or filter the invoice cases list. For more information, see [Find and open an invoice case](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/t-find-and-open-an-invoice-case.md).


## Result

The invoice case opens, and you can review the task that the Accounts Payable Invoicing AI Specialist assigned to you.

If the Lux Workspace for Accounts Payable Operations module doesn't appear in the All menu, one of the required roles isn't assigned to your user account. Contact your administrator.

