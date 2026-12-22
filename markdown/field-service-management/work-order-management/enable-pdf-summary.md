---
title: Enable PDF summaries at work order task level
description: Generate Signed PDF summaries after completing a work order task that includes details of the work order task, related work order, responses submitted in the smart assessment questionnaire associated with it, and the assessment score.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/work-order-management/enable-pdf-summary.html
release: brazil
product: Work Order Management
classification: work-order-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Work order tasks, Set up work orders and tasks, Configure, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Enable PDF summaries at work order task level

Generate Signed PDF summaries after completing a work order task that includes details of the work order task, related work order, responses submitted in the smart assessment questionnaire associated with it, and the assessment score.

## Before you begin

Role required: wm\_agent

## Procedure

1.  Navigate to **All** &gt; **Field Service** &gt; **Configuration**.

2.  On the Field Service Configuration page, select the **Add-ons** tab.

3.  In the **Signature Capture And PDF Order Summary** panel, turn on the **Signature Capture**, **PDF Order Summary**, and **Use Document Template to generate PDF Summary** options.

    The **Work Order Document Template** and **Work Order Task Document Template** fields are displayed.

4.  Select the required template to generate the PDF from the **Work Order Task Document Template** field.

5.  Tap **Save**.


## Result

The configuration to generate signed PDF summaries at the work order task level is enabled. For more information, see [Close a work order task](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/work-order-management/close-wo-wot-mobile.md).

**Note:** Enable **Signature Capture** and **PDF Order Summary** together. If you turn on **PDF Order Summary** and leave **Signature Capture** off, the system doesn't generate a PDF summary.

