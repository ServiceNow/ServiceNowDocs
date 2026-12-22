---
title: Create a task plan template from a document
description: Create a draft task plan template by uploading a process document or diagram. An agentic workflow extracts the tasks and dependencies and generates the template for you to review.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/create-task-plan-template-from-document.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 3
keywords: [task plan template, AI agent, document upload, ServiceNow Otto]
breadcrumb: [Task Plan Templates, Case management, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a task plan template from a document

Create a draft task plan template by uploading a process document or diagram. An agentic workflow extracts the tasks and dependencies and generates the template for you to review.

## Before you begin

Role required: sn\_task\_plan.creator and platform\_ml\_di.creation\_agent

The Template Creation AI Agent, the Attachment to Task plan Template AI Agent, the Task Plan Template Creation agentic workflow, and the **Create Template** action are inactive by default. Before users can create templates from documents, an administrator must activate the agents and the workflow. The **Create Template** action is required only to start from a Task Plan Templates list.

**Note:** The agents, the workflow, and the **Create Template** action are inactive by default only on new installations. If you upgrade from an earlier version, they stay active.

Role required to activate: admin

1.  Set the application scope to **Task Plan Template AI Agents**. In any other application scope, the agentic workflow and its AI agents are read-only.
2.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Agentic Solutions**, select the **Agentic workflows** tab, and open the **Task Plan Template Creation** agentic workflow.
3.  From the workflow map, open the Attachment to Task plan Template AI Agent and the Template Creation AI Agent, and select **Activate** for each.
4.  Return to the Task Plan Template Creation agentic workflow and select **Activate**.
5.  To make the workflow discoverable in the ServiceNow Otto panel, on the agentic workflow, in the **Channels** section, turn on **Otto panel**, and then select **Save**.
6.  To use the **Create Template** button on Task Plan Templates lists, navigate to **All** &gt; **Now Experience Framework** &gt; **Declarative Actions** &gt; **List Actions**, open the **Create Template** action for the Task Plan Template \[sn\_task\_plan\_template\] table, select the **Active** check box, and select **Update**.

## About this task

Instead of building a task plan template manually, upload a process document \(such as an SOP or process diagram\). The agentic workflow identifies the tasks and dependencies and generates a draft template for you to review before publishing.

The workflow supports image, PDF, and DOCX files. You can create a template in one of two ways, described in the following step.

## Procedure

1.  Do one of the following.

    -   If an administrator has activated the **Create Template** action, on any Task Plan Templates list, select **Create Template**. Because this request is tied directly to the workflow, the panel opens and prompts you to upload a document.
    -   Open the ServiceNow Otto panel from the top navigation, available on any page. Because this panel isn't tied to a specific workflow, describe what you want — for example, "create a template from a document" — and ServiceNow Otto suggests the matching workflow.

        The agent prompts you to upload a document that describes the process.

        **Note:** By default, the Task Plan Template Creation workflow isn't discoverable in the panel. To make it discoverable, an administrator must turn on the **Otto panel** channel for the workflow in AI Agent Studio.

2.  Select **Click here to upload a file** and select an image, PDF, or DOCX file that describes the process.

    The agentic workflow processes the uploaded file, extracts the tasks, and identifies the dependencies between them.

3.  If the workflow finds similar task plan templates, review them before continuing.

    Make sure the Task Plan Template table is indexed for AI Search. If it isn't indexed, the workflow doesn't detect or display similar templates.

    -   Select `No` to use one of the existing templates instead. The workflow ends the request.
    -   Select `Yes` to continue creating a new template.
4.  Review the draft template summary that the agent returns.

    The summary shows the template created, along with its template items and dependencies, and includes a link to the new template.


## Result

The task plan template is created in the Draft state. You can edit the template items, template item conditions, and dependencies before you publish the template.

## What to do next

Review and edit the draft template as needed. For more information about the actions available in the Draft state, see [Task plan templates states and actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/task-plan-templates-states.md).

