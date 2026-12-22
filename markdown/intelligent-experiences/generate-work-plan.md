---
title: Platform Generate my work plan agentic workflow
description: Use the Platform Generate my work plan agentic workflow to create personalized work plans for currently assigned work.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/generate-work-plan.html
release: australia
topic_type: concept
last_updated: "2026-10-29"
reading_time_minutes: 8
breadcrumb: [Platform agentic workflows, Agentic workflows, AI assets, Enable AI experiences]
---

# Platform Generate my work plan agentic workflow

Use the Platform Generate my work plan agentic workflow to create personalized work plans for currently assigned work.

## Generate my work plan overview

The Generate my work plan agentic workflow creates personalized work plans based on current assigned work. This reduces manual effort and guesswork in work planning. The AI agents identify and retrieve work assigned to the user on Task tables, predict effort required to complete work, and generate an actionable work plan. The agentic workflow estimates effort based on historical records related to the open work items. The agentic workflow emphasizes the highest priority work by examining the following information:

-   SLA risk
-   Priority, state, and due date
-   Sentiment
-   Customer waiting on a reply
-   Escalation flag
-   Staleness
-   Blockers and pending approvals
-   Rejected approvals
-   Created date, as a tiebreaker only

Along with the plan itself, the agentic workflow also provides reasoning behind its decisions for creating the plan. Plans are stored in the Work Plans \[sn\_uxc\_gen\_ai\_work\_plan\] table.

You can enable the agentic workflow so it is accessible in the ServiceNow Otto panel. Optionally, you can add triggers or UI actions so users can invoke the agentic workflow in other ways. See [Select channels and access](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/channels-access-aw-new.md) and [Add a trigger](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/add-trigger-aw-new.md) for more information.

The agents and tools that are associated with the agentic workflow are provided by AI applications. To change this agentic workflow, you must [duplicate it](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/clone-ai-asset-new.md), make adjustments, and activate the duplicated version instead.

**Note:** Depending on your license, you will have access to certain application features, generative AI skills, agentic workflows, and AI agents. For more information, see [ServiceNow product tiers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-native-sku-overview.md).

## Sample utterance

After the workflow is activated in AI Agent Studio, enter `What should I work on today?` or similar phrases in the ServiceNow Otto panel to trigger the workflow. You must have the sn.now\_assist\_panel\_user role to run the workflow. Also run this workflow on the Testing page of AI Agent Studio with the same utterance in the **Task** field if you have the sn.aia\_admin role.

Users must have the sn\_uxc\_gen\_ai.platform\_ai\_work\_planner role to execute the agentic workflow.

## Prerequisites and setup

To access this workflow, you must have ServiceNow Otto for Platform installed on your instance. You can get this by installing any other AI application.

Now LLM is not a supported LLM provider for the Generate my work plan agentic workflow.

## Role filtering

Role required: sn\_uxc\_gen\_ai.platform\_ai\_work\_planner

Agentic workflows and their AI agents use [role masking](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/implement-aias-security-new.md) to determine which users can access them. Ones installed with your applications have specific roles that come included with the application. If you select **Users with specific roles** for user access, you must configure the security controls to include these roles. For the instructions to change the security controls, see [Define security controls for an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/define-sec-controls-aw.md).

In the data access settings, add the roles that can read the tables containing the records to consider for work plans. For example, add the itil role to the agentic workflow's list of approved roles so that it can access incident records.

## Additional configuration

The Now Assist Skill Config \[sn\_nowassist\_skill\_config\] record for **Generate my work plan config** contains the following Now Assist Skill Config Var Sets \[sn\_nowassist\_skill\_config\_var\_set\]:

-   **Work Plan Config**: General settings for the agentic workflow, such as how many tasks appear in the work plan and whether time estimates and next actions are included. These settings apply across all tables.
-   **Work plan Table Config**: Settings for a specific table whose tasks are prioritized. The default Var Set is for the Task table.
-   **User Schedule Config**: Settings for where the agentic workflow finds each user's schedule.

To change the settings in an existing Var Set, do the following while in the Platform AI Agents and Skills scope:

-   Go to the Now Assist Skill Config \[sn\_nowassist\_skill\_config\] table.
-   Open the record named **Generate my work plan config**.
-   In the Now Assist Skill Config Var Set related list, select the Var Set to edit.
-   Edit the variable values.
-   Save or update the record.

|Field|Default|Description|
|-----|-------|-----------|
|Max tasks shown|10|Number of tasks users see in their list output.|
|Next actions limit|—|Show how many tasks include AI-generated next actions. Tasks beyond this limit receive effort bucket estimates only.|
|Include time estimates|true|Show estimated duration and suggested times for each task using the user's work schedule.|
|Include next action|false|Shows AI-generated next steps for users to take for each task. Produces potential next workflows the user can execute.|
|Exclude task table|false|Excludes the default task table from prioritizing. Use only when all records are in explicitly configured child tables.|

The following is the default Work plan Table Config var set for the Task table. You can duplicate this var set and configure the duplicate for other tables.

|Field|Description|
|-----|-----------|
|Table|Required. The table name for the tasks to prioritize \(for example, incident or sc\_req\_item\).|
|Conditions|Conditions that determine which tasks will get prioritized in the work plan \(encoded query, applied before the assigned-to filter\).|
|Assigned to field|The field assigned to the current user, used to filter records specific to the logged-in user. Default: assigned\_to.|
|Record fields|Values passed as inputs to the workflow to generate the work plan \(CSV of extra GR fields sent in the AI prompt\).|
|Time worked|Time taken to finish a task end-to-end, used to estimate the effort. Must be a timer-type field. Default: time\_worked.|
|Order by|Lets you choose how tasks are arranged before the LLM prioritizes them. JSON array: `[{"column":"priority","direction":"ASC"}]`.|
|GAF Config|Optional GAF configuration ID used to identify similar records when prioritizing. Preferred over AIS when present.|
|AIS Search Profile|The search profile to be considered during AI search. Used when GAF Config is not set.|
|AIS Search Fields|Fields to be considered during the AI search.|
|AIS Return Fields|The fields from the table that AIS should return alongside similar records.|

|Field|Description|
|-----|-----------|
|Table|Required. The schedule table, which stores the user's schedule records.|
|Conditions|Conditions applied to the schedule table to determine the user's schedule.|
|Schedule column|Required. The user's schedule is fetched from this field. The value must be a reference field pointing to cmn\_schedule.|

## Accessing the Generate my work plan agentic workflow

To access the agentic workflow in AI Agent Studio:

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Agentic Solutions**.
2.  Select the **Agentic workflows** tab.
3.  Select **Generate my work plan**.

To access the agentic workflow in the legacy AI Agent Studio:

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Create and manage**.
2.  Select **Generate my work plan**.

The first step of the guided setup includes a complete list of included AI agents. Selecting the name of an AI agent opens it in AI Agent Studio, where you can see the full description, role, list of steps, and tools. Tools are displayed in the second step of the AI agent guided setup, **Add tools and information**.

## In-product agentic AI and UI actions

By default, after the agentic workflow is activated, it is accessible in the ServiceNow Otto panel.

To enable users to access agentic workflows with UI actions, you can open the agentic workflow in AI Agent Studio and navigate to the **Select channels and access** step. You can select a UI action as a possible way to access the workflow.

If you don't see your UI actions after configuring it in AI Agent Studio, ensure that the property **com.glide.agentic\_processes\_view.enabled** is set to `true`. See [Enable the in-product experience for agentic AI processes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/enable-inproduct-aia.md).

## Testing the Generate my work plan agentic workflow

Manually test an agentic workflow execution or access on the Testing page of AI Agent Studio if you have the sn.aia\_admin role and all other roles configured [in the security controls](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/define-sec-controls-aw.md). Start a manual test, select a test type and the name of the workflow, and use utterances in the **Task** field like the following samples. See [Test an agentic workflow execution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/test-aia-use-case.md).

To evaluate the agentic workflow over many different execution logs, run an [automated evaluation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/execute-aia-eval.md).

## AI agents used in the Generate my work plan agentic workflow

The following table lists the agents used in the Generate my work plan agentic workflow.

**Important:** In the **Select channels and status** step of each AI agent's guided setup, verify that the **Status** toggle is turned on to activate the AI agent.

|AI agent name|AI agent description|Role required|
|-------------|--------------------|-------------|
|Prioritize work AI Agent​|Dynamically orders tasks based on parameters like urgency, priority, SLAs, sentiment, and impact.|sn\_uxc\_gen\_ai.platform\_ai\_work\_planner|
|Suggested Actions AI Agent| |sn\_uxc\_gen\_ai.platform\_ai\_suggested\_actions|
|Update work plan AI Agent| |itil and sn\_uxc\_gen\_ai.platform\_ai\_work\_planner|

## Other Platform agentic workflows

For more information on other agentic workflows associated with the Platform workflow, see [Platform agentic workflows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/platform-use-cases.md).

