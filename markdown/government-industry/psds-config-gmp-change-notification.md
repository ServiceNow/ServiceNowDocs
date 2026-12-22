---
title: Change a notification
description: Change when an award management notification is sent, who receives it, or what it says.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-config-gmp-change-notification.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 2
keywords: [change notification, email notification, workspace notification, portal bell notification]
breadcrumb: [Foundation, Grants Management, Playbooks and Solutions, Configure agent workspaces, Configure, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Change a notification

Change when an award management notification is sent, who receives it, or what it says.

## Before you begin

Role required: admin

## About this task

Grants Management sends 28 notifications on three channels. All of them are active after installation. Each notification is a record that an administrator can change or switch off. The channel decides which table holds the record.

|Channel|Number|Recipient|Covers|
|-------|------|---------|------|
|Email|8|The user the record is assigned to. Six also go to the award contact.|Milestone and disbursement state changes, due-date reminders, missed due dates|
|Workspace|8|The user the record is assigned to, usually the grant program manager|Submitted, resubmitted, due soon, overdue|
|Portal bell|12|The award contact|Award activated, new milestone or disbursement, due soon, overdue, returned, completed, approved, disbursed|

For each notification and when it is sent, see [Award management notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-notifications-ref.md).

## Procedure

1.  In the navigator filter, enter the table for the channel, followed by `.list`.

    -   Email: `sysevent_email_action.list`
    -   Workspace: `sys_notification.list`
    -   Portal bell: `sn_ex_sp_notifs_portal_notification_content_config.list`
2.  Open the notification to change.

3.  Change the fields that the channel allows.

    |Channel|What you can change|
    |-------|-------------------|
    |Email|**Active**, **When to send**, **Who will receive**, **Subject**, **Message**|
    |Workspace|**Active**, **When to send**, **Who will receive**. The heading and message are on the linked notification content record.|
    |Portal bell|**Active**, the message template, the icon, and the record the notification opens|

4.  Select **Update**.


## Result

The change applies to notifications sent from now on. To stop a notification without deleting it, clear the **Active** check box on its record.

## What to do next

An upgrade can overwrite a changed notification. To keep a custom version, clear **Active** on the notification that ships with the application and create your own. See [Add your own notification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-add-notification.md).

**Parent Topic:**[Configure Grants Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-foundation.md)

**Previous topic:**[Create a document template for Grants Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-create-doc-template.md)

**Next topic:**[Add your own notification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-add-notification.md)

**Related topics**  


[Add your own notification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-add-notification.md)

[Change when reminders are sent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-change-reminder-schedule.md)

[Award management notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-notifications-ref.md)

