---
title: Prioritize Shopping Hub email notifications
description: To ensure that your customers receive the focused Shopping Hub email notifications, over the global notifications that are sent by default from the platform team, you can manually add a condition to suppress them.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/sourcing-and-procurement-operations/prioritize-email-notifications.html
release: brazil
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Using Shopping Hub, Use, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Prioritize Shopping Hub email notifications

To ensure that your customers receive the focused Shopping Hub email notifications, over the global notifications that are sent by default from the platform team, you can manually add a condition to suppress them.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **System Notification** &gt; **Notifications**.

2.  Search for and open the **Activity Stream @Mention Email** record.

3.  Select the hyperlink on the information message to edit it.

4.  On the **When to send** tab, add the condition: "Table does not contain sn\_shop\_"

    \[Omitted image "spo-prioritize-sh-email-notifications.png"\] Alt text: Adding a condition manually to suppressdefault global notifications

5.  Save the record.


**Parent Topic:**[Using Shopping Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/sourcing-and-procurement-operations/use-shoppinghub-portal.md)

