---
title: Create a web embeddable module for approvals
description: Create a reusable web embeddable module that provides the approval interface to your CPQ quote experience.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/create-web-embeddable-module-for-approvals.html
release: brazil
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 1
keywords: [web embeddable, approval interface, embeddable module, Web Embeddables, approvals]
breadcrumb: [Set up approvals prerequisites, Advanced Approval Management, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a web embeddable module for approvals

Create a reusable web embeddable module that provides the approval interface to your CPQ quote experience.

## Before you begin

The approval tenant setting must be enabled for your microservices instance.

Role required: sn\_embeddable\_core.emb\_admin

## About this task

The web embeddable module creates a reusable approval interface component. The Preview Approval and View Approval buttons open this component.

## Procedure

1.  Navigate to **All** &gt; **Web Embeddables** &gt; **Homepage**.

2.  Select **Create module**.

    A dialog box appears for data entry.

3.  Enter the module details.

    -   Name: enter a name for the module, for example, Approval Interface.
    -   Description: enter a short description of the module.
    -   External domain: enter the domain where the components are embedded.
    -   ServiceNow custom domain: enter the custom domain for your instance.
    -   Theme: keep the default theme, Coral.
    -   Icon: add the thumbnail image for the module.
4.  Select **Create module**.

    The module appears on the **Homepage** under **Your module**. A default group named **Group 1** is created for the module.

5.  Open the module, and then select the **Components** tab.

6.  Add a component instance to **Group 1**, and then select **Advanced Approvals** as the component type.

7.  Configure the properties of the component instance, and then select **Save**.


## What to do next

Continue with [Configure approval events](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-approval-events.md).

