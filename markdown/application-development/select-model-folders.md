---
title: Select an AI model and workspace folders
description: Select the AI model the agent uses, confirm its connection, and set the folders it can work in without asking for approval.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/select-model-folders.html
release: brazil
topic_type: task
last_updated: "2026-09-27"
reading_time_minutes: 1
keywords: [general settings, AI model, workspace folders, local models]
breadcrumb: [Chats in Arc, Use, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Select an AI model and workspace folders

Select the AI model the agent uses, confirm its connection, and set the folders it can work in without asking for approval.

## Before you begin

Role required: sn\_app\_arc.user

## Procedure

1.  Navigate to **Settings** &gt; **General**.

2.  Under **Connection &amp; Model**, select a model from the **AI Model** list.

    To use a different model for a single chat, select a model from the model list in the message box.

    The list shows the models your ServiceNow instance provides. Arc starts on the model your instance marks as its default. If your instance doesn't mark one, Arc uses the newest Opus model in the list.

3.  Select **Test Connection**.

4.  Under **Workspace**, set the folders the agent can read and write without prompting for approval.

    Commands run in your primary folder, and new files are saved there.

    -   To add a folder, select **Add folder**. To make a folder your primary folder, select **Mark as primary**.
    -   To change a folder, select the edit icon next to it.
    -   To remove a folder, select the remove icon next to it and select **Remove folder** in the dialog box.
    -   To return to your home folder as the only workspace, select **Reset to Home**.
5.  Under **Local Models**, confirm that each model shows **Installed**.

    These models run on your device, so dictation and semantic search are processed on your device.


## Result

The agent uses the model you selected. Before the agent reads or changes anything outside your workspace folders, it asks for your approval, and you can select **Always Allow** for that path. You can revoke it later in **Settings** &gt; **Approvals**. Sensitive paths, such as SSH keys and system folders, stay blocked.

**Parent Topic:**[Chats in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/chats-arc.md)

