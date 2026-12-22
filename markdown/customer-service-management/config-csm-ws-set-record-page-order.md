---
title: Set record page order
description: Set the order value of a record page to determine the default page for displaying records in CRM Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/config-csm-ws-set-record-page-order.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Record pages, Record pages and page templates, CRM Workspace, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set record page order

Set the order value of a record page to determine the default page for displaying records in CRM Workspace.

## Before you begin

Role required: workspace\_admin, ui\_builder\_admin, admin

## About this task

Record pages can be active or inactive. Each record page also has an order value. The active record page with the lowest order number is the default page. When the system displays a record in CRM Workspace, it uses this default page to display the record information.

|Record page|Order|
|-----------|-----|
|CSM default record page|-1000|
|CSM Interaction record page|-1000|
|Email interaction record page|-1001|
|Front-line case page|1000|
|CSM voice interaction record page|2000|
|CSM centered chat interaction record page|-2000|
|Record Default|0|
|Interaction Record Page|100|

To use a different page as the default page, you need to manually switch from the existing page to the new page by changing the page order value.

## Procedure

1.  Navigate to **All** &gt; **Now Experience Framework** &gt; **UI Builder**.

2.  Select the **CRM Workspace** experience.

3.  Select the desired page in the Variants list, for example, **CSM default record page**.

4.  Set the page order value.

    1.  Select the additional actions menu for the page and then select **Edit conditions**.

    2.  Enter a value in the **Order** field.

    3.  Select **Save**.

5.  Activate the page.

    1.  Navigate to **All** &gt; **Now Experience Framework** &gt; **Experiences**.

    2.  Select the **CRM Workspace** experience.

    3.  In the **Admin panel** field, open the UX App Configuration: CRM Workspace App Config record.

    4.  Locate the page in the UX Screens related list.

    5.  Set the **Active** field to true.


**Related topics**  


[CRM Workspace record pages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/csm-config-workspace-record-pages.md)

