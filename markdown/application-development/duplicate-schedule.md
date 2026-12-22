---
title: Duplicate a schedule in Arc
description: Copy an existing schedule as a starting point for a new one, so that you don't have to enter the same details again.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/duplicate-schedule.html
release: brazil
topic_type: task
last_updated: "2026-10-26"
reading_time_minutes: 1
keywords: [duplicate schedule, copy schedule, scheduled tasks]
breadcrumb: [Create and manage scheduled tasks in Arc, Use, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Duplicate a schedule in Arc

Copy an existing schedule as a starting point for a new one, so that you don't have to enter the same details again.

## Before you begin

At least one schedule must exist. For more information, see [Create and manage scheduled tasks in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/create-scheduled-tasks.md).

Role required: sn\_app\_arc.user

## About this task

-   The original schedule stays as it is. The copy is a separate schedule that you can change before you save it.
-   The copy keeps the original's model and instance. You can't duplicate a schedule whose ServiceNow instance isn't connected. Reconnect the instance first.

## Procedure

1.  In Arc, select **Schedules** in the sidebar.

    Each schedule appears as a card that shows its name, instruction, how often it runs, and its next and last run.

2.  On the schedule's card, select the duplicate icon.

3.  As needed, change the values in the **Name** and **Message** fields, or the settings under **What time?**.

4.  Select **Schedule it**.


## Result

The new schedule appears as its own card in the **Schedules** list.

**Parent Topic:**[Create and manage scheduled tasks in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/create-scheduled-tasks.md)

