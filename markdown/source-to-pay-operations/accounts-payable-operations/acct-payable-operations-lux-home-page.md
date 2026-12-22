---
title: LUX Workspace for Accounts Payable Operations
description: The LUX Workspace for Accounts Payable Operations lists tasks that the Accounts Payable Invoicing AI Specialist assigns to you for invoices that require human judgment.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/acct-payable-operations-lux-home-page.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: concept
last_updated: "2026-11-25"
reading_time_minutes: 4
breadcrumb: [Explore, LUX Workspace for Accounts Payable Operations, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# LUX Workspace for Accounts Payable Operations

The LUX Workspace for Accounts Payable Operations lists tasks that the Accounts Payable Invoicing AI Specialist assigns to you for invoices that require human judgment.

The LUX Workspace for Accounts Payable Operations application processes invoices with the Accounts Payable Invoicing AI Specialist, AI agents, and configurable rules. Most invoices move through every step without manual work. When an invoice needs a human agent, the application assigns a task to the right role and shows what to do. The home page lists tasks, so that you spend your time on exceptions and approvals instead of searching for them.

The Accounts Payable Invoicing AI Specialist in the LUX Workspace processes supplier invoices from receipt to posting in the ERP system. Your organization sets a confidence threshold. When the Accounts Payable Invoicing AI Specialist meets the threshold at a step, the invoice moves on without manual work. When it does not, or when the invoice needs approval, the Accounts Payable Invoicing AI Specialist assigns a task to a human agent.\[Omitted image "LUX-home-page.png"\] Alt text: Lux Workspace for Accounts Payable Operations

## Sidebar controls

The sidebar contains the logo, search, home link, and records group.

<table id="table-page-layout"><thead><tr><th>

Area

</th><th>

Location

</th><th>

Purpose

</th></tr></thead><tbody><tr><td>

Logo and My ServiceNow landing page

</td><td>

Left

</td><td>

Select it to return to the LUX home page at any time.

</td></tr><tr><td>

Search

</td><td>

Left

</td><td>

The **Search** icon opens the global search box. The prompt reads "Search is now even smarter. Find knowledge, records, people and more." Type a term to search across knowledge, records, and people.

</td></tr><tr><td>

Expand and collapse the sidebar

</td><td>

Left

</td><td>

The **Expand sidebar** and **Collapse sidebar** controls switch the sidebar between full width \(icons and labels\) and icons only. You can also drag the sidebar edge, or use the left and right arrow keys when the sidebar is selected. Press Enter to collapse it.

</td></tr><tr><td>

Home

</td><td>

Left

</td><td>

The **Home** link opens the home page.

</td></tr><tr><td>

Records

</td><td>

 

</td><td>

Select **Records** to show three lists.-   **Invoice cases**- All invoice cases. Columns: Number, Supplier invoice number, Supplier, Status, Due date, Amount invoiced \(transaction currency\), Invoice,Assignment group, Assigned to, Priority, and Updated.
-   **Purchase orders**- All purchase orders. Columns: Number, ERP number, Status, Supplier, Order type, Business owner, Total amount, and Purchase requisition.
-   **Suppliers** - Supplier main records. Columns: Number, Legal name, ERP supplier code, Global company, Preferred, Onboarded, Relationship status, Website, and Industry.

To use the lists:

-   Select a record number \(for example, `INVC0001001`\) to open the record form.
-   The **Actions** button above each list opens list-level actions.
-   A footer such as "Showing 1-9 of 9" shows how many records are listed.
-   Typical invoice case statuses: Exceptions found, Approved, and Accepted. Typical purchase order statuses: Ordered, Partially Delivered, Delivered, Payment Pending, Closed Paid, and Closed Canceled.
-   Cases handled automatically show AP Invoicing AI specialist under Assigned to.
-   Priority shows the urgency of the record.
-   Updated shows the timestamp of the record.

</td></tr></tbody>
</table>## User controls

Select your name in the bottom left to open the menu. The menu shows your name and roles.

|Option|Purpose|
|------|-------|
|**Impersonate User**|Temporarily view the platform as another user. Available only with the right role.|
|**Profile**|View your user profile.|
|**Preferences**|Set personal options.|
|**Logout**|Sign out of the instance.|

## Home page widgets

The home page widgets show what needs your action, your workload, and the invoices the AI Specialist processed.

## Top priorities

The **Top priorities** widget shows what needs your attention first.

-   **Last refreshed** shows when the data last updated. Use the **Refresh priorities** icon to reload it.
-   **Summary** gives a short statement of your workload. When there is nothing to do, it reads "Nothing needs your review right now. Every invoice and case in your portfolio is clear right now. New work will appear here as it arrives."
-   The **About Top priorities** icon is meant to explain the widget.

## My workload

The **My workload** widget shows a donut chart of the invoices waiting for your review, with the total in the center \("need your review"\).

Switch the view with the toggle option.

<table id="table-workload-views"><thead><tr><th>

View

</th><th>

Groups

</th></tr></thead><tbody><tr><td>

**By type**

</td><td>

-   Split and classification
-   Extraction
-   Exceptions
-   Approval
-   Rejection
-   ERP

</td></tr><tr><td>

**By deadline**

</td><td>

-   Overdue
-   Due to pay today
-   Due to pay this week
-   Due to pay later
-   No due date yet

</td></tr></tbody>
</table>Each group lists its invoice count. Select a group to filter the queue to the invoices that need that step.

Widget icons: **About My workload**, **Refresh My workload**, and **Collapse My workload** \(hides or shows the widget\).

## Invoices processed

The **Invoices processed** widget shows how many invoices the AI Specialist processed.

-   Select a period: **24 hours**, **7 days**, or **30 days**.
-   With no activity, the widget shows "No invoices processed in the last 24 hours. Invoices appear here as the AI Specialist processes them."
-   When there is activity, the widget shows the automation rate. The automation rate is the share of invoices processed with no human step \(for example, 50% means AI completed 1 of 2 on its own\).
-   Widget icons: **About Invoices processed**, **Refresh Invoices processed**, and **Collapse Invoices processed**.

