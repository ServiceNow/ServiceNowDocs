---
title: Change when reminders are sent
description: Change the time of day that the scheduled jobs send due-date reminders and overdue notices.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-config-gmp-change-reminder-schedule.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 1
keywords: [reminder schedule, scheduled jobs, due date reminders, overdue notices]
breadcrumb: [Foundation, Grants Management, Playbooks and Solutions, Configure agent workspaces, Configure, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Change when reminders are sent

Change the time of day that the scheduled jobs send due-date reminders and overdue notices.

## Before you begin

Role required: admin

## About this task

Due-date reminders and overdue notices aren't sent the moment a due date passes. Four scheduled jobs send them once a day at 03:30 UTC.

|Job|Sends|
|---|-----|
|Daily Milestone Due Date Check|A reminder for each milestone due in the next one to five days|
|Check for Overdue Milestones|An overdue notice for each milestone one or two days past its due date|
|Daily Disbursement Due Date Check|A reminder for each disbursement due in the next one to five days|
|Check for Overdue Disbursement|An overdue notice for each disbursement one or two days past its due date|

Two more daily jobs, Set Milestone state to Missed and Set Disbursement Task state to Overdue, change the record state rather than send notifications.

## Procedure

1.  In the navigator filter, enter `sysauto_script.list`.

2.  Open the job to change.

3.  Change **Time**, and then select **Update**.


## Result

The job runs at the new time. The five-day reminder window and the one-to-two-day overdue window are set in each job's script. Changing them requires a script change, so plan it with your development team.

**Parent Topic:**[Configure Grants Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-foundation.md)

**Previous topic:**[Add your own notification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-add-notification.md)

**Next topic:**[Change award states that can be edited](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-change-editable-states.md)

**Related topics**  


[Change a notification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-change-notification.md)

[Add your own notification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-add-notification.md)

[Award management notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-notifications-ref.md)

