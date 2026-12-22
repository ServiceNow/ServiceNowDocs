---
title: View changes in the change log
description: When Autonomous Engineer completes a turn, it updates the change log.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/ae-ccl-preview-tab.html
release: australia
topic_type: concept
last_updated: "2026-12-14"
reading_time_minutes: 1
keywords: [ServiceNow Studio, changelog, Autonomous Engineer]
audience: programmer
breadcrumb: [Use, Autonomous Engineer, Agentic development on the ServiceNow AI Platform, Building applications]
category: AI-assisted application development
---

# View changes in the change log

When Autonomous Engineer completes a turn, it updates the change log.

To review what a background agent worker did during execution, open the work item and select the **Log** tab. The **Log** tab shows the chat history of the background agent, including the messages it sent and received during the work item build.

## Change log

Use the change log to do the following actions:

-   View the changes made during your chat
-   Approve and deploy changes to an update set

The change log displays the following:

-   The **Files** list displays all the files that Autonomous Engineer updated during your chat. The categories mirror the ones in the ServiceNow Studio Navigator panel.
-   The overview section shows the plan and actions Autonomous Engineer took based on the chat.

After your changes are complete, you can prompt Autonomous Engineer to `Mark the chat complete`. The changes from the chat are packaged together into an update set. You can find the update set on the **Deployment** tab on the ServiceNow Studio home page. For more information on deployment, see [Deploying what you built with Build Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/build-agent-deployment.md).

**Parent Topic:**[Using Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-using-autonomous-engineer.md)

