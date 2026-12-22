---
title: Set up a new chat or work item alert
description: Set up an audible alert to notify you when a new chat or work item arrives in your Agent Workspace inbox. Only agents who are subscribed to the corresponding service channel can change the settings.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/conversational-interfaces/advanced-work-assignment/set-up-new-chat-alert-agent-workspace.html
release: brazil
product: Advanced Work Assignment
classification: advanced-work-assignment
topic_type: task
last_updated: "2026-12-21"
reading_time_minutes: 2
breadcrumb: [Configure, Advanced Work Assignment, Manage people and work, Conversational Interfaces]
category: translation-type:source
solution_area: Platform
solution_area_id: SOLU014
---

# Set up a new chat or work item alert

Set up an audible alert to notify you when a new chat or work item arrives in your Agent Workspace inbox. Only agents who are subscribed to the corresponding service channel can change the settings.

## Before you begin

-   Install the Agent Chat plugin \(com.glide.interaction.awa\).
-   Enable Desktop Notifications for browser.

Role required: agent

## About this task

**Note:** Notifications play a crucial role in an agent's workflow. However, as browsers continue optimizing resource usage, they may pause or suppress notifications in certain environments or scenarios. To ensure agents receive timely alerts, we recommend thorough testing and adjustments to user settings and behavior. Keep in mind that each browser has its own implementation and restrictions, so what works in one may not work in another.

## Procedure

1.  In your Agent Workspace inbox, select the settings icon \(\[Omitted image "gear.png"\] Alt text:\).

2.  To receive desktop notifications for new items in your inbox, turn on **Inbox Desktop Notifications**.

    These notifications are delivered if the Agent Workspace browser tab is open but not currently in focus.

3.  To receive audible alerts for new items in your inbox, turn on **Inbox Audio Alerts**.

    These alerts are delivered if the Agent Workspace browser tab open, it doesn't matter whether the tab is in focus or in the background.

4.  To receive notifications for new Inbox work items anywhere in the workspace, turn on **Inbox Workspace Notifications**.

    This option displays only if the admin has created and enabled the **glide.awa.work\_item.notifications.enabled** system property.

5.  To receive desktop notifications for new conversations in your inbox, turn on **Conversation Desktop Notifications**.

    These notifications are delivered if the Agent Workspace browser tab is open but not currently in focus.

6.  To receive audible alerts for new chats in your inbox, turn on **Conversation Audio Alerts**.

    These notifications are delivered if the Agent Workspace browser tab is open, it doesn't matter whether the tab is in focus or in the background.

7.  To receive browser notifications, you must have this set-up:

    1.  Chrome as your browser.

    2.  Configured to receive Conversation Desktop Notifications.

    3.  Workspace browser tab is not in focus.

    4.  There is a new message on a conversation assigned to you.

    For additional information, see [Setting up Agent Chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/agent-chat/ac-configure-agent-chat.md).


