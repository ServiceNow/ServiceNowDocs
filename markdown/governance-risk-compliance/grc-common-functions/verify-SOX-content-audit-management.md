---
title: Verify the SOX Content Pack in Audit Management
description: After importing the SOX Content Pack, verify and edit the entity types, entities, audit engagements, audit tasks, test templates, and test plans within the Audit Management application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-common-functions/verify-SOX-content-audit-management.html
release: brazil
product: GRC Common Functions
classification: grc-common-functions
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [SOX content pack, GRC content packs, Common GRC features, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Verify the SOX Content Pack in Audit Management

After importing the SOX Content Pack, verify and edit the entity types, entities, audit engagements, audit tasks, test templates, and test plans within the Audit Management application.

## Before you begin

Role required: Audit Admin \(sn\_audit.admin\)

## Procedure

1.  Navigate to **All** &gt; **Audit** &gt; **Entity Type**.

    A **SOX Processes** entity type is added and is used to generate the SOX entities:

    -   Accounts Receivable
    -   Accounts Payable
    -   Commissions
    -   Equity
    -   Entity Level
    -   Financial Reporting
    -   Fixed Assets
    -   General Ledger
    -   Human Resources
    -   In Scope Application
    -   Inventory
    -   ITGC
    -   Payroll
    -   Purchasing
    -   Revenue Recognition
    -   SAP
    -   SDLC
    -   Tax
    -   Travel and Expense
    -   Treasury
    \[Omitted image "SOX-profile-type.png"\] Alt text: Profiles

2.  Under the Profile filters related list, a filter is added to query the SOX processes table for the generation of SOX profiles.\[Omitted image "SOX-profile-filter.png"\] Alt text: Profile Types

3.  Navigate to **Audit** &gt; **All Engagements**.

    The **SOX Audit** engagement has been added in the Scope state with the following fields set as empty:

    -   **Assigned to**
    -   **Auditor**
    -   **Approver**
    \[Omitted image "SOX-audit-engagement.png"\] Alt text: Engagement

4.  Navigate to **Audit** &gt; **All Audit Tasks**.

5.  In the search bar, enter `SOX` in the **Name** field.

    **Note:** The names of all SOX-related audit tasks start with **SOX**.

    The SOX Audit tasks have been added with the following fields:

    -   **Type** is interview or walkthrough
    -   **Assigned to** is empty
    -   **Assigned parent \(engagement\)** is SOX Audit
    \[Omitted image "SOX-audit-tasks.png"\] Alt text: Audit Tasks

6.  Navigate to **Audit** &gt; **Audit Testing** &gt; **Test Templates**.

    The SOX test templates have been added and assigned to policy statements.

    \[Omitted image "SOX-test-templates.png"\] Alt text: Test Templates

7.  Navigate to **Audit** &gt; **Audit Testing** &gt; **Test Plans**.

    The SOX test plans have been generated for controls based on the test templates.

    \[Omitted image "SOX-test-plans.png"\] Alt text: Test Plans


## Result

For information about the SOX Audit Dashboard, see [SOX Content Pack dashboard and reports](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/grc-SOX-compliance-content-pack.md).

**Parent Topic:**[Sarbanes-Oxley \(SOX\) Content Pack](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/sn-store-SOX-governance-risk-compliance.md)

