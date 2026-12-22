---
title: Platform Help optimize team productivity agentic workflow
description: Use the Platform Help optimize team productivity agentic workflow to gather relevant information about tasks automatically and make decisions about priorities and assignments.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/help-optimize-productivity.html
release: australia
topic_type: concept
last_updated: "2026-10-27"
reading_time_minutes: 7
breadcrumb: [Platform agentic workflows, Agentic workflows, AI assets, Enable AI experiences]
---

# Platform Help optimize team productivity agentic workflow

Use the Platform Help optimize team productivity agentic workflow to gather relevant information about tasks automatically and make decisions about priorities and assignments.

## Help optimize team productivity overview

The Help optimize team productivity agentic workflow offers multiple capabilities that can enhance your team's performance. Improving assignments based on previous work and balancing workloads, the agentic workflow can address problems that traditional work assignment rules may have.

The agentic workflow performs the following tasks:

-   Analyzes historical performance of team members
-   Calculates workloads relative to each team member's typical capacity
-   Enables proactive team management with data-driven insights

By default, you can enable the agentic workflow so it is accessible in the ServiceNow Otto panel. Optionally, you can add triggers or UI actions to allow users to invoke the agentic workflow in other ways. See [Select channels and access](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/channels-access-aw-new.md) and [Add a trigger](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/add-trigger-aw-new.md) for more information.

The agents and tools that are associated with the agentic workflow are provided by AI applications. If you want to change this agentic workflow, you must [duplicate it](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/clone-ai-asset-new.md), make adjustments, and activate the duplicated version instead.

**Note:** Depending on your license, you will have access to certain application features, generative AI skills, agentic workflows, and AI agents. For more information, see [ServiceNow product tiers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-native-sku-overview.md).

## Sample utterance

After the workflow has been activated in AI Agent Studio, use the following formula for your utterance to trigger the agentic workflow: "Give me optimized assignment evaluations for the \[assignment group name\] assignment group." For example, "Give me optimized assignment evaluations for the Software assignment group" or similar phrases in the ServiceNow Otto panel to trigger the workflow. You must name the specific assignment group you're allocating work for.

You must have the sn.now\_assist\_panel\_user role to run the workflow. You can also run this workflow on the Testing page of AI Agent Studio with the same utterance in the Task field if you have the sn.aia\_admin role.

## Prerequisites and setup

To access this workflow, you must have ServiceNow Otto for Platform installed on your instance, which you can get if you install any other AI application.

## Role filtering

Role required: sn\_uxc\_gen\_ai.platform\_ai\_help\_allocate\_work

Agentic workflows and their AI agents use [role masking](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/implement-aias-security-new.md) to determine which users can access them. Ones installed with your applications have specific roles that come included with the application. If you select **Users with specific roles** for user access, you must configure the security controls to include these roles. For the instructions to change the security controls, see [Define security controls for an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/define-sec-controls-aw.md).

In the data access settings, you must also add the necessary roles to enable reading of the tables for records assigned to team members. For example, you can add the itil role to the agentic workflow's list of approved roles so that it can access Incident records.

## Additional configuration

The Now Assist Skill Config \[sn\_nowassist\_skill\_config\] record for **Optimal Ticket Assignment** contains two Now Assist Skill Config Var Sets \[sn\_nowassist\_skill\_config\_var\_set\]:

-   **AI Agent Work Allocator**: Settings for how the agentic workflow evaluates team members' workloads and past work and which tickets it considers for assignment.
-   **Trigger frequency**: Settings for running the agentic workflow automatically on a schedule.

To change the settings in an existing Var Set, do the following while in the Platform AI Agents and Skills scope:

-   Go to the Now Assist Skill Config \[sn\_nowassist\_skill\_config\] table.
-   Open the record named **Optimal Ticket Assignment**.
-   In the Now Assist Skill Config Var Set related list, select **Work Allocator** or **Trigger frequency**.
-   Edit the variable values.
-   Save or update the record.

The Help optimize team productivity configuration variable sets include the following config types and variables.

<table><thead><tr><th>

Config field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Tickets per batch

</td><td>

The number of tickets processed by the agentic workflow for evaluation per batch.

 Default: 50

</td></tr><tr><td>

Lookback period for metrics calculation \(in days\)

</td><td>

How many days back to include in metric calculations. Records beyond the maximum time frame aren't included in evaluation, even if asked for in the user utterance.

 Default: 60

</td></tr><tr><td>

Assignment Group

</td><td>

The assignment group whose tickets are used for evaluation, analysis, and recommendations.

</td></tr><tr><td>

Table for Query

</td><td>

The table used to gather information about the work assigned to team members.

 Default: Task

</td></tr><tr><td>

Backlog Ticket Query

</td><td>

Filter conditions for determining what counts as "backlog" work for team members to complete.

</td></tr><tr><td>

Similarity Score Fields

</td><td>

Fields to consider for calculating which tasks are similar to the one that needs assigning. For example, selecting category and subcategory as similarity score fields includes those fields in calculating whether a team member has worked on similar assignments.

</td></tr><tr><td>

Enabled filters

</td><td>

Filters used for defining which agents are eligible for work assignment. Options include location, language, and skills.

 Default: Location and language

</td></tr><tr><td>

Location filter scope

</td><td>

Defines the location variable used for filtering. Options include city, country, and state/province.

</td></tr></tbody>
</table><table><thead><tr><th>

Config field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Enable scheduled job

</td><td>

Enable the agentic workflow to run on its own using a scheduled job.

</td></tr><tr><td>

Assignment Group

</td><td>

The assignment group whose tickets are used for evaluation, analysis, and recommendations.

</td></tr><tr><td>

Scheduled job

</td><td>

The name of the scheduled job that runs to trigger the agentic workflow.

</td></tr><tr><td>

Scheduler frequency

</td><td>

How often the scheduled job runs and triggers the agentic workflow.

</td></tr></tbody>
</table>## Accessing the Help optimize team productivity agentic workflow

To access the agentic workflow in AI Agent Studio:

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Agentic Solutions**.
2.  Select the **Agentic workflows** tab.
3.  Select **Help optimize team productivity**.

To access the agentic workflow in the legacy AI Agent Studio:

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Create and manage**.
2.  Select **Help optimize team productivity**.

The first step of the guided setup includes a complete list of included AI agents. Selecting the name of an AI agent opens it in a new browser tab, where you can see the full description, role, list of steps, and tools. Tools are displayed in the second step of the AI agent guided setup, Add tools and information.

## In-product agentic AI and UI actions

By default, after the agentic workflow is activated, it is accessible in the ServiceNow Otto panel.

To enable users to access agentic workflows with UI actions, you can open the agentic workflow in AI Agent Studio and navigate to the **Select channels** step. You can select a UI action as a possible way to access the workflow.

If you don't see your UI actions after configuring it in AI Agent Studio, ensure that the property **com.glide.agentic\_processes\_view.enabled** is set to `true`. See [Enable the in-product experience for agentic AI processes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/enable-inproduct-aia.md).

## Testing the Help optimize team productivity agentic workflow

You can manually test an agentic workflow execution or access on the Testing page of AI Agent Studio if you have the sn.aia\_admin role and all other roles configured [in the security controls](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/define-sec-controls-aw.md). Start a manual test, select a test type and the name of the workflow, and use utterances in the Task field like the following samples. See [Test an agentic workflow execution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/test-aia-use-case.md).

If you want to evaluate the agentic workflow over many different execution logs, run an [automated evaluation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/execute-aia-eval.md).

## AI agents used in the Help optimize team productivity agentic workflow

The following table lists the agents that are used in the Help optimize team productivity agentic workflow.

**Important:** In the Define availability step of each AI agent's guided setup, make sure that the Status toggle is enabled to activate the AI agent.

|AI agent name|AI agent description|Role required|
|-------------|--------------------|-------------|
|Work Allocator AI Agent|Streamlines ticket management by automatically fetching backlog tickets, evaluating agent workloads and performance metrics, and assigning tickets to agents in a way that optimizes distribution and operational efficiency.|sn\_uxc\_gen\_ai.platform\_ai\_help\_allocate\_work|

## Other Platform agentic workflows

For more information on other agentic workflows that are associated with the Platform workflow, see [Platform agentic workflows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/platform-use-cases.md).

