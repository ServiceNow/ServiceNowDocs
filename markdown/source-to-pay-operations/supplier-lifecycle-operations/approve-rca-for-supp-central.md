---
title: Approve restricted caller access privileges manually
description: Approve restricted caller access \(RCA\) privileges to allow cross-scope access to the Supplier Collaboration Portal.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/supplier-lifecycle-operations/approve-rca-for-supp-central.html
release: brazil
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Restricted caller access approvals, Install Supplier Collaboration Portal, Configure, Supplier Lifecycle Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Approve restricted caller access privileges manually

Approve restricted caller access \(RCA\) privileges to allow cross-scope access to the Supplier Collaboration Portal.

## Before you begin

Log in to the Supplier Collaboration Portal as an admin.

Role required: admin

## About this task

RCA privileges define cross-scope access to an application, an event, or an application resource.

## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **Application Restricted Caller Access**.

2.  In the search field of the Source Scope column, enter `Supplier Collaboration Portal`.

    **Note:** The source scope records for the Supplier Collaboration Portal are displayed on the Application Restricted Caller Access form in the Platform UI only after you log in to the Supplier Collaboration Portal as an admin.

3.  Select and hold \(or right-click\) the Source Scope column header and select **Group By Source Scope**.

4.  Expand the **Supplier Collaboration Portal** source scope.

5.  Select and open each source scope record and set the **Status** field to **Allowed**.

6.  Select **Update**.


**Parent Topic:**[Restricted caller access approvals for Supplier Collaboration Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/rca-approvals.md)

**Related topics**  


[Run the fix script for RCA approvals]()

[Run the fix script for RCA approvals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/run-rca-fix-script.md)

