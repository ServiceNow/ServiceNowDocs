---
title: Enable intent tracking for interactions
description: Enable the intent and resolution detection flow to support intent tracking analytics.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/enable-intent-tracking-for-interactions.html
release: brazil
topic_type: task
last_updated: "2026-11-12"
reading_time_minutes: 1
keywords: [intents, interactions, analytics]
breadcrumb: [Configure email agentic workflows, Use agentic workflows in emails, Notification agent and agentic workflows in Notifications, Notifications, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Enable intent tracking for interactions

Enable the intent and resolution detection flow to support intent tracking analytics.

## Before you begin

Role required: admin

## About this task

Follow these steps to enable the intent and resolution detection flow.

After an interaction gets closed as complete, the intent and resolution detection flow runs. The flow identifies what the user asked, if the intent was resolved, and who resolved it if so. It creates a tracking record to support intent analytics.

The intent and resolution detection flow is turned off by default and requires manual activation.

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Business Rules**.

2.  Search for `Process Interaction for Intent`.

3.  Select the name to open the record.

    The **Table** field displays `Interaction [interaction]`.

4.  Select the **Active** check box.

5.  Select **Update**.

6.  Confirm the script action is active.

    1.  Navigate to **All** &gt; **System Policy** &gt; **Events** &gt; **Script Actions**.

    2.  Search for `Analyze Interaction for Intent`.

    3.  Select the name to open the record.

        The **Event name** field displays `sn_notif_agents.find_interaction_intent`.

    4.  Select the **Active** check box.

    5.  Select **Update**.


## Result

After each voice interaction gets closed as complete, the intent and resolution detection flow creates a tracking record for it to support performance analytics.

## What to do next

View intent and resolution metrics on Voice page of Assistant analytics. For more information, see [Voice page in assistant analytics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/voice-assistant-analytics.md).

