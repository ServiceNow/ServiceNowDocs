---
title: Configure notifications for Simplified Request Management
description: Review the preconfigured request notifications and add or deactivate notifications to keep stakeholders informed about requested items and catalog tasks.
locale: en-us
canonical_url: https://www.servicenow.com/docs/r/it-service-management/configure-notifications-request-management.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
keywords: [Request Management, notifications, catalog tasks, email notification]
breadcrumb: [Configuring Simplified Request Management, Configuring the fulfiller experience in Simplified IT Service Management, Configure ITSM experiences in Simplified IT Service Management, Configure and integrate, Simplified IT Service Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure notifications for Simplified Request Management

Review the preconfigured request notifications and add or deactivate notifications to keep stakeholders informed about requested items and catalog tasks.

## Before you begin

Role required: admin and sn\_request\_admin

## About this task

Notifications keep stakeholders informed about requested items and catalog tasks. Default notifications are preconfigured with the Employee notification template and the Service Catalog category.

## Procedure

1.  From the header of your ServiceNow instance, navigate to **All** &gt; **Admin Home**.

2.  From the **Manage your products** section, select **View product overview** for IT Service Management.

3.  On the Product Hub page for IT Service Management, from the Configure your product section, select **Configure**.

4.  On the Configuration Console, from the left navigation panel, select **ITSM fulfiller experience &gt; Request Management &gt; Notifications**.

    The Notifications page lists the preconfigured notifications with each notification's name, active status, category, email template, and conditions.

5.  Review the default notifications.

6.  To add a notification, select **Add a notification** on the top-right corner of the list.

7.  Fill in the name, table, and category for the notification.

8.  Select **Active** to enable it.

9.  On the **When to send** tab, set when the notification is sent, the event name, and any conditions.

10. On the **Who will receive** and **What it will contain** tabs, set the recipients and the email content.

11. Select **Submit**.

    For detailed information about creating email notifications, see [Create an email notification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_CreateANotification.md).

12. To deactivate a notification without deleting it, set its **Active** field to **false** in the Notifications list.

13. Select **Mark as configured** to mark this step as complete.

    As an alternative to the form-based wizard, you can also complete this configuration through the **Configure with AI** conversational flow, accessible from the banner at the top of the page.


## Result

The notification is saved and appears in the Notifications list. It fires automatically when its conditions are met.

## What to do next

You have completed all request management configuration tasks. Your Simplified Request Management is now ready for use.

**Parent Topic:**[Configuring Simplified Request Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/configuring-request-management-experience-in-it-service-management.md)

