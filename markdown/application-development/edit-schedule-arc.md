---
title: Edit a schedule in Arc
description: Change a schedule's name, instruction, or timing without creating it again from scratch.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/edit-schedule-arc.html
release: brazil
topic_type: task
last_updated: "2026-10-26"
reading_time_minutes: 1
keywords: [edit schedule, scheduled tasks]
breadcrumb: [Create and manage scheduled tasks in Arc, Use, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Edit a schedule in Arc

Change a schedule's name, instruction, or timing without creating it again from scratch.

## Before you begin

At least one schedule must exist. For more information, see [Create and manage scheduled tasks in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/create-scheduled-tasks.md).

Role required: sn\_app\_arc.user

## About this task

Editing changes the existing schedule. To keep the original and create a variation, duplicate the schedule instead.

## Procedure

1.  In Arc, select **Schedules** in the sidebar.

    Each schedule appears as a card that shows its name, instruction, how often it runs, and its next and last run.

2.  On the schedule's card, select the edit icon.

3.  As needed, change the values in the **Name** and **Message** fields or the settings under **What time?**, and turn **Reminder only** on or off.

    You can also change **Model**, and **Instance**. If the schedule's instance isn't connected, reconnect it or choose another instance.

    Some schedules that Arc creates from a chat include steps on websites, which Arc completes with Web Automation. Arc marks these schedules itself, and runs them only when the browser can be used, so that it doesn't skip website steps without telling you. To run such a schedule when the browser can't be used, for example while the Arc desktop app is closed or your administrator has turned off Web Automation, turn on **Run without the in-app browser**. Arc then skips the steps on websites, and the run says which ones it skipped. For more information, see [Web Automation in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/in-app-browser-arc.md).

4.  Select **Save changes**.


## Result

The card shows the updated details, and the schedule runs at its new time.

**Parent Topic:**[Create and manage scheduled tasks in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/create-scheduled-tasks.md)

