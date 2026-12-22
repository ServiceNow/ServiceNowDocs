---
title: Edit a notification
description: Edit notifications for Core Business Suite business units through the ServiceNow Otto conversational experience.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/core-business-suite/edit-existing-notification-using-na.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [ServiceNow Otto for Core Business Suite \(CBS\), Core Business Suite]
---

# Edit a notification

Edit notifications for Core Business Suite business units through the ServiceNow Otto conversational experience.

## Before you begin

Ensure that ServiceNow Otto in Virtual Agent is installed.

Role required: admin, sn\_cbs.admin

## Procedure

1.  Navigate to **Admin** &gt; **Admin Home**.

2.  On the Core Business Suite card, select **View product overview**.

3.  In the Configuration insights section, select **Configure**.

    The Configure Core Business Suite page opens in the Configuration Console.

4.  Select **Notifications** under the business unit you want to configure \(for example, Human Resources, Legal, Finance, Health and Safety, Workplace Services, or Source-to-Pay\).

5.  Select **Configure with ServiceNow Otto**.

    ServiceNow Otto opens the conversational panel, detects the current page context, and invokes the Notification Agent.

    **Note:** ServiceNow Otto guides you through follow‑up questions and requests confirmation before saving changes.

6.  Select **Edit an existing notification**, or enter a natural‑language prompt.

    Example prompts:

    -   `Edit/update/modify notification for [BU name] case assignment to fulfiller`.
    -   `Edit/update/modify notification for [BU name] case resolution or closure to employee`.
    -   `Edit/update/modify notification for managers when direct reports open an [BU name] request`.
7.  Enter the name of the email notification when prompted.

    ServiceNow Otto retrieves the notification record and displays a link for review.

8.  Review the notification record.

9.  Enter the changes you want to make.

    ServiceNow Otto applies your updates and presents the revised notification details.

10. Review the updated notification details and confirm.

    ServiceNow Otto saves the changes and displays a success message.


