---
title: Platform Identify ways to improve service agentic workflow
description: Use the Platform Identify ways to improve service agentic workflow to analyze feedback, performance metrics, and historical trends that identify areas for service improvement.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/service-improvement.html
release: australia
topic_type: concept
last_updated: "2026-10-27"
reading_time_minutes: 8
breadcrumb: [Platform agentic workflows, Agentic workflows, AI assets, Enable AI experiences]
---

# Platform Identify ways to improve service agentic workflow

Use the Platform Identify ways to improve service agentic workflow to analyze feedback, performance metrics, and historical trends that identify areas for service improvement.

## Identify ways to improve service overview

The Identify ways to improve service agentic workflow analyzes customer survey results and generates a report with key metrics, trends, and recommendations for process improvement. The analysis also identifies operational trends and recurring patterns, and it highlights positive and negative feedback themes.

You can use the analysis to help identify areas for improving service delivery and customer satisfaction. After the analysis is generated, you can continue the conversation to ask follow-up questions or download the analysis as a PDF or Word document.

By default, you can enable the agentic workflow so it is accessible in the ServiceNow Otto panel. Optionally, you can add triggers or UI actions to allow users to invoke the agentic workflow in other ways. See [Select channels and access](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/channels-access-aw-new.md) and [Add a trigger](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/add-trigger-aw-new.md) for more information.

The agents and tools that are associated with the agentic workflow are provided by AI applications. If you want to change this agentic workflow, you must [duplicate it](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/clone-ai-asset-new.md), make adjustments, and activate the duplicated version instead.

**Note:** Depending on your license, you will have access to certain application features, generative AI skills, agentic workflows, and AI agents. For more information, see [ServiceNow product tiers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-native-sku-overview.md).

## Sample utterance

After the workflow is activated in AI Agent Studio, enter similar phrases to the following in the ServiceNow Otto panel to trigger the workflow. You can also run this workflow on the Testing page of AI Agent Studio with the same utterance in the Task field if you have the sn.aia\_admin role.

When invoking the agentic workflow, if you want to use additional filters, such as metric name or category, use the name of the field in the utterance. For example, "Identify ways to improve services for the Hardware category" is more likely to analyze the correct records than "Identify ways to improve Hardware."

The formula for the utterance is "Identify ways to improve services for \[table\] survey records within the last \[time period\] for the \[Name\] \[filter field name\]." For example:

-   Analyze incident survey records within the last 3 months
-   Make suggestions for continuous service improvement based on surveys within the last 40 days
-   Summarize incident surveys to improve Hardware services based on survey results within the last 2 years
-   Give ideas for improving case resolution based on Post-Case metric type survey results over the last month

Ensure that filtering is enabled for the field value you want to use. Check the Now Assist Skill Config to see the default filter fields. You can customize the workflow if you want to enable filtering on additional fields. See **Survey Filter configuration** below.

## Prerequisites and setup

To access this workflow, you must have ServiceNow Otto for Platform installed on your instance. You can get this by installing any other AI application.

Because this agentic workflow relies on survey data, you must have Assessment records associated with task tables to analyze.

## Role filtering

Role required: sn\_uxc\_gen\_ai.platform\_ai\_improve\_services

Agentic workflows and their AI agents use [role masking](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/implement-aias-security-new.md) to determine which users can access them. Ones installed with your applications have specific roles that come included with the application. If you select **Users with specific roles** for user access, you must configure the security controls to include these roles. For the instructions to change the security controls, see [Define security controls for an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/define-sec-controls-aw.md).

In the data access settings, add the necessary roles to enable reading of the Assessment table and other required tables. For example, add the itil role to the agentic workflow's list of approved roles so it can access incident records.

## Additional configuration

The Now Assist Skill Config \[sn\_nowassist\_skill\_config\] record for **Identify ways to improve service** contains three Now Assist Skill Config Var Sets \[sn\_nowassist\_skill\_config\_var\_set\]:

-   **Survey analysis input config**: Settings for the agentic workflow in general, such as the maximum number of records analyzed, the analysis time frame, and the follow-up actions available. These settings apply across all tables.
-   **Survey Filter**: Settings for the survey table and the fields that users can include when invoking the agentic workflow.
-   **UXC Table Filter**: Settings for a specific task table and the fields that users can include when invoking the agentic workflow. The default Var Set is for the Task table.

To change the settings in an existing Var Set, do the following while in the Platform AI Agents and Skills scope:

-   Go to the Now Assist Skill Config \[sn\_nowassist\_skill\_config\] table.
-   Open the record named **Identify ways to improve service**.
-   In the Now Assist Skill Config Var Set related list, select the Var Set you want to edit.
-   Edit the variable values.
-   Save or update the record.

<table><thead><tr><th>

Config field

</th><th>

Description

</th><th>

Default value

</th></tr></thead><tbody><tr><td>

Maximum number of records

</td><td>

Maximum number of records included in analysis

</td><td>

500

</td></tr><tr><td>

Analysis Time Frame

</td><td>

Time range, in months, for the survey analyzer to examine records to identify trends. Users can specify smaller ranges when running the agentic workflow, but this value defines the maximum limit.

</td><td>

3

</td></tr><tr><td>

Post Analysis Actions

</td><td>

List of possible follow-up actions a user can take before the agentic workflow completes.

</td><td>

-   Download analysis
-   Get more info

</td></tr></tbody>
</table><table><thead><tr><th>

Config field

</th><th>

Description

</th><th>

Default value

</th></tr></thead><tbody><tr><td>

Table name

</td><td>

Table that the filter applies to

</td><td>

Assessment Instance \[asmt\_assessment\_instance\]

</td></tr><tr><td>

Fields

</td><td>

Field values that the user can add in the user utterance to filter assessment data when invoking the agentic workflow

</td><td>

Metric type.Name

</td></tr></tbody>
</table><table><thead><tr><th>

Config field

</th><th>

Description

</th><th>

Default value

</th></tr></thead><tbody><tr><td>

Table name

</td><td>

Table that the filter applies to

</td><td>

Task \[task\]

</td></tr><tr><td>

Fields

</td><td>

Fields that the user can add when invoking the agentic workflow

</td><td>

-   Assignment group.Name
-   Service.Name
-   Configuration item.Name

</td></tr></tbody>
</table>## Accessing the Identify ways to improve service agentic workflow

To access the agentic workflow in AI Agent Studio:

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Agentic Solutions**.
2.  Select the **Agentic workflows** tab.
3.  Select **Identify ways to improve service**.

To access the agentic workflow in the legacy AI Agent Studio:

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Create and manage**.
2.  Select **Identify ways to improve service**.

The first step of the guided setup includes a complete list of included AI agents. Selecting an AI agent name opens it in a new browser tab, where you can see the full description, role, list of steps, and tools. Tools are displayed in the second step of the AI agent guided setup, Add tools and information.

## In-product agentic AI and UI actions

By default, after the agentic workflow is activated, it is accessible in the ServiceNow Otto panel.

To enable users to access agentic workflows with UI actions, you can open the agentic workflow in AI Agent Studio and navigate to the **Select channels and access** step. You can select a UI action as a possible way to access the workflow.

If you don't see your UI actions after configuring it in AI Agent Studio, ensure that the property **com.glide.agentic\_processes\_view.enabled** is set to `true`. See [Enable the in-product experience for agentic AI processes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/enable-inproduct-aia.md).

## Testing the Identify ways to improve service agentic workflow

You can manually test an agentic workflow execution or access on the Testing page of AI Agent Studio if you have the sn.aia\_admin role and all other roles configured [in the security controls](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/define-sec-controls-aw.md). Start a manual test, select a test type and the workflow name, and use utterances in the Task field like the following samples. See [Test an agentic workflow execution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/test-aia-use-case.md).

To evaluate the agentic workflow over many different execution logs, run an [automated evaluation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/execute-aia-eval.md).

## AI agents used in the Identify ways to improve service agentic workflow

The following table lists the agents used in the Identify ways to improve service agentic workflow.

**Important:** In the Select channels and access of each AI agent's guided setup, verify that the Status toggle is enabled to activate the AI agent.

|AI agent name|AI agent description|Role required|
|-------------|--------------------|-------------|
|Survey Analysis AI agent|Acquires survey data within the specified time range and analyzes it for ways to improve services|sn\_uxc\_gen\_ai.platform\_ai\_improve\_services|

## Other Platform agentic workflows

For more information on other agentic workflows associated with the Platform workflow, see [Platform agentic workflows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/platform-use-cases.md).

