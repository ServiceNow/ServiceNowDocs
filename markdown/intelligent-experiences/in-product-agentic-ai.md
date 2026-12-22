---
title: In-product experience for agentic AI
description: Dedicated spaces in workspaces and in the Core UI enable you to use agentic workflows and AI specialists directly in record forms. You can view agentic AI progress and previous executions, and you can answer follow-up questions for ones that require human supervision.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/in-product-agentic-ai.html
release: australia
topic_type: concept
last_updated: "2026-12-09"
reading_time_minutes: 5
breadcrumb: [Agentic workflows, AI assets, Enable AI experiences]
---

# In-product experience for agentic AI

Dedicated spaces in workspaces and in the Core UI enable you to use agentic workflows and AI specialists directly in record forms. You can view agentic AI progress and previous executions, and you can answer follow-up questions for ones that require human supervision.

## Agentic AI in the Core UI and workspaces

Agentic AI can help you accomplish complex tasks, such as generating resolution notes for cases and incidents or investigating problems and root causes. You can view agentic AI running on a record in the AI Workflows panel, available in both the Core UI form and in workspaces. When agentic AI requires human supervision, you can answer questions, approve next steps, or provide other input. You can monitor current progress and review historical runs to compare results.

To create UI actions for your agentic workflows, open the agentic workflow in AI Agent Studio, navigate to the [Select channels and access](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/channels-access-aw.md) step in the guided setup, and create a UI action.

\[Omitted image "inproduct-ai.png"\] Alt text: Service Operations Workspace with the AI Workflows open

## Agentic workflow execution list

The list of agentic AI execution cards can be filtered by execution state, and you can change the active filters at any time.

**Note:** The **Ready for review** state differs from the **Completed** state in that the former indicates the agentic AI has generated some output. Agentic AI without an output is marked only as **Completed**.

The **Owner** identifies the user responsible for answering follow-up questions. Only the specified user can provide answers to progress the agentic AI, though others can view the questions asked.

\[Omitted image "inproduct-ai-filter.png"\] Alt text: Filter dropdown for agentic workflow executions

Each card displays the current or final processing message. To view the full list of processing messages, select the agentic workflow card to open the details.

For currently running workflows, time estimates based on previous executions are displayed. For completed workflows, the cards show the total time taken.

The execution list also displays the results of any workflows triggered in the ServiceNow Otto panel or triggered automatically by events, after they are complete.

## Agentic workflow execution details

When you select a specific agentic workflow, you can view its processing messages and history. Processing messages indicate which steps the agentic workflow has already completed and which are still in progress.

You can modify the processing messages for an AI agent or tool in AI Agent Studio. For an AI agent, open the AI agent and go to the [Select channels and access](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/channels-access-aia.md) step. For a tool, open the AI agent, go to the [Add tools and information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/add-tool-aia.md) step, and select the tool to open the form modal.

\[Omitted image "inproduct-ai-processing.png"\] Alt text: Processing messages in the AI Workflows panel

The history section of the card can display previous answers to follow-up questions. For completed agentic workflows, you can review the final output in the history if one exists. When an output is available, you can view the sources behind the AI's reasoning by selecting the information icon. Citations can include Knowledge Base articles and lists of records.

To copy the text of the final output of an agentic workflow, select the copy icon.

\[Omitted image "inproduct-ai-output.png"\] Alt text: Output of an agentic workflow

## Fields updated with agentic AI

When an agentic workflow changes the value of a field, ServiceNow Otto displays a label beneath the field value indicating that the value was modified by AI.

## AI presence indicator

While an agentic workflow is in progress on a record, an icon \[Omitted image "inproduct-ai-indicator.png"\] Alt text: AI workflow indicator appears at the top of the record form alongside other UI actions. Selecting it shows how many agentic workflows are running on the record and the general status of each.

To cancel an agentic workflow that is in progress, select the more options icon on the agentic workflow card, and then select **Cancel**.

## Alerts for agentic workflow status changes and required input

When an agentic workflow changes states, such as when it completes or has a follow-up question, an alert appears at the top of the screen. If the workflow generates an output, you can select the **Review** button to view the final result.

## Troubleshooting

If the AI Workflows panel is not visible, check the following:

-   Ensure that the property **com.glide.agentic\_processes\_view.enabled** is set to `true`.
-   Check whether the Workspace user preferences have **Show the sidebar** toggled on. If this setting is not enabled, the AI Workflows panel will not display. To access this setting, select the profile icon in the header while on a Workspace page, then select **Preferences**. The setting is located on the Workspace tab.
-   For visibility on records in the Core UI, ensure that you have added either the **AI Activity Inline** or **AI Activity Sidebar** to the form view. See [Add AI Activity Interactive View Experience in the Core UI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/add-interactive-view-coreui.md) for the steps to configure the form view.
-   Check if the user has the sn\_now\_canvas\_ai.interactive\_view\_user role.

If an agentic AI process is stuck in In Progress state, perform the following:

-   Ensure that the AI workflows panel is visible for the user that started the process. If a process requires input from a user, but the user can't see the AI workflows panel to give the input, the process won't be able to continue.
-   Update the UI action associated with the process.
    1.  Open the agentic AI asset in AI Agent Studio.
    2.  In the **Channels** section of the setup, delete the active UI action.
    3.  If the asset is associated with a ServiceNow application, repair or update the associated plugin.
    4.  Create a UI action in AI Agent Studio.
-   Manually test the execution of an agentic AI asset in AI Agent Studio to identify possible runtime failures.

