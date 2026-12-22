---
title: Add your own notification
description: Create a notification of your own that the application sends when an award, milestone, or disbursement changes state.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-config-gmp-add-notification.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 1
keywords: [add notification, custom notification, events, sn\_svc\_appl\_pgm\_mg]
breadcrumb: [Foundation, Grants Management, Playbooks and Solutions, Configure agent workspaces, Configure, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add your own notification

Create a notification of your own that the application sends when an award, milestone, or disbursement changes state.

## Before you begin

Role required: admin

## About this task

The application sends an event whenever an award, milestone, or disbursement changes state. Use one of these events to send a notification of your own.

## Procedure

1.  In the navigator filter, enter `sysevent_register.list`.

2.  Filter **Event name** to start with `sn_svc_appl_pgm_mg.` to list the events that the application sends.

    For example, `sn_svc_appl_pgm_mg.ms.returned` is sent when a milestone is returned, and `sn_svc_appl_pgm_mg.disb.approved` when a disbursement is approved.

3.  Create a record in the table for the channel, as listed in [Change a notification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-change-notification.md).

4.  In **When to send**, set the trigger to **Event is fired** and select the event.

5.  Set the recipient.

    -   For email, use the **Assigned to** field, or select **Event parameter 1 contains recipient** to send to the award contact. The events in the previous step, such as `sn_svc_appl_pgm_mg.ms.returned` and `sn_svc_appl_pgm_mg.disb.approved`, pass the award contact in event parameter 1.
    -   For a portal notification, the award contact also arrives in event parameter 1.
6.  Enter the subject and message, and then select **Submit**.


## Result

The application sends the notification the next time the event occurs. Because the notification is a record of your own, an upgrade doesn't change it.

**Parent Topic:**[Configure Grants Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-foundation.md)

**Previous topic:**[Change a notification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-change-notification.md)

**Next topic:**[Change when reminders are sent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-change-reminder-schedule.md)

**Related topics**  


[Change a notification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-change-notification.md)

[Change when reminders are sent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-change-reminder-schedule.md)

[Add a custom notification to the portal bell](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-custom-bell-notification.md)

[Award management notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-notifications-ref.md)

