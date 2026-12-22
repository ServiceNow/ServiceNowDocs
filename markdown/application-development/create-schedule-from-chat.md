---
title: Create a schedule from a chat in Arc
description: Ask Arc in a chat to run a task or remind you at a set time, without opening the scheduling window.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/create-schedule-from-chat.html
release: brazil
topic_type: task
last_updated: "2026-10-26"
reading_time_minutes: 1
keywords: [schedule from chat, scheduled tasks, reminders]
breadcrumb: [Create and manage scheduled tasks in Arc, Use, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Create a schedule from a chat in Arc

Ask Arc in a chat to run a task or remind you at a set time, without opening the scheduling window.

## Before you begin

Role required: sn\_app\_arc.user

## About this task

-   When your request says what to do and when, Arc creates the schedule for you. Schedules you create in a chat appear in the **Schedules** list alongside the schedules you create in the **Schedules** window.
-   A schedule you create in a chat runs on that chat's ServiceNow instance. To run it on a different instance, name that instance by its label in your request.

## Procedure

1.  In Arc, open a chat, and then in the message box describe the task and when it should run.

    `Remind me every day at 9:00 AM to check my emails`

2.  Select the send icon.

    Arc sets up the schedule and confirms when it runs and when the first run happens.

3.  To check the new schedule, select **Schedules** in the sidebar.


## Result

The schedule runs at the time you asked for. Each run appears in the chat list, which you can filter to **Scheduled**.

## What to do next

To change, copy, pause, run, or delete the schedule, see [Create and manage scheduled tasks in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/create-scheduled-tasks.md).

**Parent Topic:**[Create and manage scheduled tasks in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/create-scheduled-tasks.md)

