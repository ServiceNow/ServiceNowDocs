---
title: Connect SPW to Jira
description: Connect Strategic Planning Workspace to Jira to enable the integration between the applications.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/strategic-planning/connect-spw-to-jira.html
release: brazil
product: Strategic Planning
classification: strategic-planning
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 1
breadcrumb: [Configure, SPW Jira Integrations, Strategic Planning, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Connect SPW to Jira

Connect Strategic Planning Workspace to Jira to enable the integration between the applications.

## Before you begin

Role required: sn\_jira\_int.user

## Procedure

1.  Navigate to **All** &gt; **Strategic Planning** &gt; **Jira Integration** &gt; **Jira Instances**.

2.  Select your Jira instance.

3.  Click **Get Webhook Callback URL** and copy the URL.

    The button appears only when the **State** field shows Not connected or Connection failed. If the instance is connected, click **Disconnect** first.

4.  Set up a webhook using this URL in Jira Administration.

    This action is done outside your ServiceNow instance. In Jira, select the settings icon, select **System**, and then select **Advanced** &gt; **WebHooks**. Create a webhook with the following settings:

    -   **URL**: The callback URL that you copied.
    -   Sprint events: created, deleted, updated, started, and closed.
    -   Board events: created, deleted, and updated.
    -   Issue events: created, updated, and deleted, for all issues.
    -   Comment events: created, updated, and deleted.
    -   Project events: created, updated, and deleted.
    -   **Exclude body**: No.
    [Registering a webhook via the Jira administration console](https://developer.atlassian.com/server/jira/platform/webhooks/#registering-a-webhook-via-the-jira-administration-console)

5.  On the Jira instance form, select **Connect**.


## Result

If the connection is successful, the **State** field on your Jira instance record shows **Connected**. Jira sends update events to the webhook that you created.

## What to do next

[Import Jira projects to SPW](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/strategic-planning/imports-jira-projects-to-spw.md).

