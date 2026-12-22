---
title: Create and manage scheduled tasks in Arc
description: Schedule Arc to run an instruction once or on a repeating schedule, and run, edit, copy, pause, or delete any schedule from one list.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/create-scheduled-tasks.html
release: australia
topic_type: task
last_updated: "2026-10-26"
reading_time_minutes: 4
keywords: [scheduled tasks, schedules, blueprints, reminders, Custom Reminder]
breadcrumb: [Use, ServiceNow Arc, Enable AI experiences]
---

# Create and manage scheduled tasks in Arc

Schedule Arc to run an instruction once or on a repeating schedule, and run, edit, copy, pause, or delete any schedule from one list.

## Before you begin

Role required: sn\_app\_arc.user

## About this task

-   Use schedules for tasks that repeat, or for a task to run once at a set time.
-   All schedules run in your device's local time.
-   You can have up to 50 schedules. If Arc is closed at a scheduled time, that run is marked missed and the schedule moves on to its next time instead of running late.
-   Scheduled runs can use Web Automation while the Arc desktop app is open, and pause for you when a page requires you to sign in or complete a check. A run in a new chat starts signed out. If a run can't start, the chat and the schedule's card in **Schedules** say why. For more information, see [Web Automation in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/in-app-browser-arc.md).


## Procedure

1.  In Arc, select **Schedules** in the sidebar.

    The **Schedules** window lists your schedules. If you don't have any yet, it shows **No Schedules Yet**.

2.  Select **Add New Schedule**.

3.  Select a blueprint, or select **Custom Reminder** to write your own instruction.

    Blueprints are ready made routines, grouped under **Rituals &amp; Planning**, such as **Morning Briefing** and **Weekly Review**, and **Comms &amp; Follow-ups**, such as **Standup Digest** and **Inbox Sweep**. A blueprint fills in the details for you.

    Other blueprints are grouped under **Tickets &amp; Incidents**, such as **Incident Watch** and **Change Request Watch**, and **Dev**, which has **PR Review Digest**. **Custom Reminder** is listed first, under **Start Fresh**.

4.  In the **Name** field, enter a name for the schedule, and in the **Message** field, enter the instruction for Arc to run.

    For **Custom Reminder**, you can describe the task in one line in the field under **Message**, and then select **Generate with AI** to have Arc write the full instruction for you. Review and edit the instruction before you save.

5.  Under **What time?**, select how often the schedule runs, and then set the date and time.

    Select **Once**, **Every day**, **Weekdays \(Mon–Fri\)**, **Weekly**, **Monthly**, or **Every N minutes**. Times use 24 hour local time.

6.  In **Model**, select the model that runs the schedule.

    **Model** starts on **Use default**, followed by the name of the model set in Settings. With the default, each run uses whatever model is set in Settings at the time. The list shows the models your ServiceNow instance provides.

7.  In **Instance**, select the ServiceNow instance that the schedule runs on.

    **Instance** appears only when you have a secondary instance. It starts on **Use default**, followed by your primary instance's name, and lists your secondary instances by name. Every run goes to the instance you select. If that instance isn't connected when the schedule runs, the run fails, and the chat and the schedule's card say why. For more information, see [Manage your ServiceNow instances in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/manage-servicenow-instances-arc.md).

8.  To get a notification instead of having Arc run the instruction, select **Reminder only**.

    **Reminder only** appears only for **Custom Reminder**, because blueprints run as a task. Use it when you want to be reminded of something, such as calling a colleague. Leave it off when you want Arc to do the work, such as fetching your unread email every morning.

9.  Select **Schedule it**.

    The schedule appears as a card in the **Schedules** list.

10. Manage a schedule from its card.

    -   To run a schedule right away, select **Run now**. The schedule keeps its regular time.
    -   To change a schedule, select **Edit**.
    -   To create a similar schedule, select **Duplicate**. The new schedule starts with the same details.
    -   To pause or resume a schedule, turn its toggle off or on.
    -   To remove a schedule, select **Delete**.
    To find a schedule, enter part of its name in the **Search schedules** field. To update the list, select the refresh icon.


-   **[Create a schedule from a chat in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/create-schedule-from-chat.md)**  
Ask Arc in a chat to run a task or remind you at a set time, without opening the scheduling window.
-   **[Edit a schedule in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown)**  
Change a schedule's name, instruction, or timing without creating it again from scratch.
-   **[Duplicate a schedule in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/duplicate-schedule.md)**  
Copy an existing schedule as a starting point for a new one, so that you don't have to enter the same details again.
-   **[Pause or resume a schedule in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/pause-schedule.md)**  
Stop a schedule from running for a while without deleting it, and turn it back on when you need it again.
-   **[Run a schedule now in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/run-schedule-now.md)**  
Run a schedule right away, outside its regular time, for example to test a new schedule or get a result early.
-   **[Delete a schedule in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/delete-schedule.md)**  
Remove a schedule you no longer need so that it stops running.

**Parent Topic:**[Using ServiceNow Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/servicenow-cowork-using.md)

