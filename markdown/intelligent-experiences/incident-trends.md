---
title: Platform Analyze task trends agentic workflow
description: Use the Platform Analyze task trends agentic workflow to detect recurring task patterns and root causes and get recommendations to prevent them from happening in future.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/incident-trends.html
release: australia
topic_type: concept
last_updated: "2026-10-28"
reading_time_minutes: 12
breadcrumb: [Platform agentic workflows, Agentic workflows, AI assets, Enable AI experiences]
---

# Platform Analyze task trends agentic workflow

Use the Platform Analyze task trends agentic workflow to detect recurring task patterns and root causes and get recommendations to prevent them from happening in future.

## Analyze task trends overview

The Analyze task trends agentic workflow enhances task management by detecting recurring patterns, predicting disruptions, and suggesting proactive resolution to reduce downtime and improve reliability. Trending task are grouped and analyzed to identify common recurring issues and root causes. The agentic workflow generates citations for representative records of each group and recommendations that can help managers prevent the issues from reoccurring.

After the analysis is generated, you can continue the conversation to do the following:

-   Get a summary of each group analysis. You have to specify which group you would like to get a summary of.
-   Download the analysis as a PDF or Word document.
-   Get more information about the analysis by asking follow-up questions. For example, you can ask why certain suggestions were generated.
-   Analyze the next ten groups. Each analysis is done for the top 10 trending groups at a time. You can continue analyzing more groups with the same filters within the same conversation, but the other actions for the previous group are no longer available.

The exact options for follow-up actions available can be configured.

By default, the Analyze task trends agentic workflow only analyzes closed tasks, but you can configure it to also investigate open tasks. See the **Additional configuration** section for how to enable that option.

The default input fields considered for analysis are the following:

-   Short Description
-   Description
-   Resolution Notes
-   Resolution Code
-   Subcategory
-   Category

You can con figure additional input fields using a Now Assist Skill Config Var Set \[sn\_nowassist\_skill\_config\_var\_set\]. See the Additional configuration section for more information.

By default, you can enable the agentic workflow so it is accessible in the ServiceNow Otto panel. Optionally, you can add triggers or UI actions to allow users to invoke the agentic workflow in other ways. See [Select channels and access](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/channels-access-aw-new.md) and [Add a trigger](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/add-trigger-aw-new.md) for more information.

The agents and tools that are associated with the agentic workflow are provided by AI applications. If you want to change this agentic workflow, you must [duplicate it](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/clone-ai-asset-new.md), make adjustments, and activate the duplicated version instead.

**Note:** Depending on your license, you will have access to certain application features, generative AI skills, agentic workflows, and AI agents. For more information, see [ServiceNow product tiers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-native-sku-overview.md).

## Sample utterance

After the workflow has been activated in AI Agent Studio, use similar queries to the following to run the agentic workflow with ServiceNow Otto assistants. You can also test this workflow in AI Agent Studio with the same utterance if you have the sn.aia\_admin role.

The structure of the utterance is "Analyze \[record type\] within \[time frame\]." Each utterance must include the name of the table and the time frame to analyze. If the utterance doesn't include these things, the agentic workflow prompts you for more information.

The time frame specified by the user can't exceed the maximum value set by the Analysis time frame configuration.

When invoking the agentic workflow, if you want to use additional filters, such as assignment group or category, use the name of the field in the utterance. For example, "Analyze incident trends assigned to the Hardware group" is more likely to analyze the correct records than "Analyze Hardware incident trends."

-   Analyze incident trends related to payment issues within the last two months
-   Analyze case trends within the last month
-   Analyze HR case trends with High Priority within the last two years
-   Analyze incident and problem trends within the last two weeks

## Prerequisites and setup

To access this workflow, you must have ServiceNow Otto for Platform installed on your instance. You can get this by installing any other AI application.

For this agentic workflow to behave as expected, you should have at least 500 records on your task table.

You must also have the Group Action Framework \(GAF\) plugins installed and configured for the tables you want to analyze. See [Group Action Framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/group-action-framework.md) for more information on what GAF is and how to set it up. The Incident, Case and HR Case tables use the default GAF grouping records.

If you want this agentic workflow to categorize records differently from the main application, you can use a custom action strategy skill. See the Additional configuration section below.

**Note:** If you create a duplicate of an action strategy skill, ensure that **Optimized prediction** is enabled to use AI Search as your fallback. You can leave it unchecked if you don't use AI Search on your instance.

## Role filtering

Role required: sn\_uxc\_gen\_ai.platform\_ai\_analyze\_trnds

Agentic workflows and their AI agents use [role masking](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/implement-aias-security-new.md) to determine which users can access them. Ones installed with your applications have specific roles that come included with the application. If you select **Users with specific roles** for user access, you must configure the security controls to include these roles. For the instructions to change the security controls, see [Define security controls for an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/define-sec-controls-aw.md).

In the data access settings, you must also add the necessary roles to enable reading of the tables for the records you want to access for trend analysis. For example, you can add the itil role to the agentic workflow's list of approved roles so that it can access Incident records.

## Additional configuration

The Now Assist Skill Config \[sn\_nowassist\_skill\_config\] record for **Analyze Task Trends** contains two Now Assist Skill Config Var Sets \[sn\_nowassist\_skill\_config\_var\_set\]:

-   **Task Trends Input Config**: Settings for the agentic workflow in general. These settings apply across all tables.
-   **Prompt parameter configuration**: Settings for a specific input table. The default Var Set is for the Task table and applies to all task tables.

To change the settings in an existing Var Set, do the following while in the Platform AI Agents and Skills scope:

-   Go to the Now Assist Skill Config \[sn\_nowassist\_skill\_config\] table.
-   Open the record named **Analyze Task Trends**.
-   In the Now Assist Skill Config Var Set related list, select **Task Trends Input Config** or **Prompt parameter configurations**.
-   Edit the variable values.
-   Save or update the record.

Changes to the default **Prompt parameter configuration** Var Set apply to all task tables. To customize the agentic workflow for specific tables, such as Incident, Case, or HR Case, create an additional Var Set for each table:

1.  On the **Analyze Task Trends** record, select **New** in the Now Assist Skill Config Var Set related list.
2.  Set **Config Type** to `Prompt Parameter Configuration`.
3.  Set the input table and define the input fields, filter fields, and GAF skills for that table.

The Var Set for a specific table overrides the settings for the general task table.

You can use custom GAF action strategy skills in any **Prompt parameter configuration** Var Set. For example, to train groupings for this agentic workflow separately from the main application, duplicate an existing action strategy skill and specify it in the Var Set. See [Group Action Framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/group-action-framework.md).

**Note:** If you use AI Search on your instance, make sure **Optimized prediction** is selected in the duplicated action strategy skill so that AI Search is the fallback. If you don't use AI Search, you can leave it cleared.

<table><thead><tr><th>

Config field

</th><th>

Description

</th><th>

Default value

</th></tr></thead><tbody><tr><td>

Post Analysis Actions

</td><td>

List of possible follow-up actions a user can take after the analysis is generated.

</td><td>

-   Get a summary
-   Get more info
-   Analyze next 10 groups
-   Download analysis

</td></tr><tr><td>

Analysis Time Frame

</td><td>

Range of time, in months, for the trends analyzer to look at records to identify trends. You can specify smaller ranges when running the agentic workflow, but this value defines the maximum lookback limit. Time beyond this limit is excluded from analysis, even if it is specified in the user utterance.

</td><td>

3

</td></tr><tr><td>

Active record analysis

</td><td>

Enable this setting for the agentic workflow to include open tasks in its analysis.

 **Note:** If you select this option, you need to set the sn\_uxc\_gen\_ai.active\_records\_enabled\_tables system property and run a Group Action Framework script to ensure that the open tasks are grouped and accessible for analysis.

1.  Go to the System Properties \[sys\_properties\] table, then open the record for **sn\_uxc\_gen\_ai.active\_records\_enabled\_tables**. The **Value** should be set to `Incident`. Other tables for active records are not supported at this time.
2.  Go to the GAF scheduled script execution \[sn\_gaf\_sysauto\_script\] table, then open the record **GAF - Active Records Run Offline Flow**. Select **Execute now** to run the script. The job may take some time to complete.

</td><td>

False

</td></tr><tr><td>

GAF Record Limit

</td><td>

Number of records analyzed per GAF record grouping.

</td><td>

8

</td></tr></tbody>
</table><table id="prompt-parameter-configuration"><thead><tr><th>

Config field

</th><th>

Description

</th><th>

Default value

</th></tr></thead><tbody><tr><td>

Input Table

</td><td>

Table that this Var Set applies to

</td><td>

Task

</td></tr><tr><td>

Input Fields

</td><td>

Additional fields that the agentic workflow can consider as context for its analysis

</td><td>

None

</td></tr><tr><td>

Filter Fields

</td><td>

Additional fields that users can include when invoking the agentic workflow

 If you want to add new fields, use the dot-walked display-label format like the default values.

</td><td>

-   Assignment group.Name
-   Service.Name
-   Configuration item.Name

</td></tr><tr><td>

Group Skill ID

</td><td>

The Group Action Framework grouping skill dedicated to arranging records into categories. You can specify a custom skill.

 See [Group Action Framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/group-action-framework.md) for information about setting up GAF.

</td><td>

No default

</td></tr><tr><td>

Action Skill ID

</td><td>

The Group Action Framework action skill dedicated to selecting and mapping representative records for each group and summarizing them. You can specify a custom skill.

</td><td>

No default

</td></tr><tr><td>

Auto Classify Frequency

</td><td>

When the grouping and action skills run again to incorporate new records for analysis

</td><td>

No default

 **Note:** If you provide a Group Skill ID and an Action Skill ID but leave the Auto Classify Frequency empty, it will default to 24 hours.

</td></tr></tbody>
</table>## Accessing the Analyze task trends agentic workflow

To access the agentic workflow in AI Agent Studio:

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Agentic Solutions**.
2.  Select the **Agentic workflows** tab.
3.  Select **Analyze task trends**.

To access the agentic workflow in the legacy AI Agent Studio:

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Create and manage**.
2.  Select **Analyze task trends**.

The first step of the guided setup includes a complete list of included AI agents. Selecting the name of an AI agent opens it in a new browser tab, where you can see the full description, role, list of steps, and tools. Tools are displayed in the second step of the AI agent guided setup, Add tools and information.

## In-product agentic AI and UI actions

By default, after the agentic workflow is activated, it is accessible in the ServiceNow Otto panel.

To enable users to access agentic workflows with UI actions, you can open the agentic workflow in AI Agent Studio and navigate to the **Select channels and access** step. You can select a UI action as a possible way to access the workflow

If you don't see your UI actions after configuring it in AI Agent Studio, ensure that the property **com.glide.agentic\_processes\_view.enabled** is set to `true`. See [Enable the in-product experience for agentic AI processes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/enable-inproduct-aia.md).

## Testing the Analyze task trends agentic workflow

You can manually test an agentic workflow execution or access on the Testing page of AI Agent Studio if you have the sn.aia\_admin role and all other roles configured [in the security controls](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/define-sec-controls-aw.md). Start a manual test, select a test type and the name of the workflow, and use utterances in the Task field like the following samples. See [Test an agentic workflow execution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/test-aia-use-case.md).

If you want to evaluate the agentic workflow over many different execution logs, run an [automated evaluation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/execute-aia-eval.md).

## Troubleshooting

When running this agentic workflow, it's possible to see an error that states "I couldn't analyze as I didn't have the required resources." This error can occur when GAF isn't configured for the table you want to analyze. See [Configure Group Action Framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/configure-gaf.md) for steps to configure GAF for the table. If you're still having issues after GAF is configured, reach out to Now Support.

You can also see a similar error if the filters specified in the utterance result in 0 records. Verify that there are records that match the filters you specified.

## AI agents used in the Analyze task trends agentic workflow

The following table lists the agents that are used in the Analyze task trends agentic workflow.

**Important:** In the Select channels and status step of each AI agent's guided setup, make sure that the Status toggle is enabled to activate the AI agent.

|AI agent name|AI agent description|Role required|
|-------------|--------------------|-------------|
|Issue trend analysis AI agent|Analyzes grouped task data to identify recurring issues and root causes. Provides detailed, actionable recommendations using structured analysis.|sn\_uxc\_gen\_ai.platform\_ai\_analyze\_trnds|

## Other Platform agentic workflows

For more information on other agentic workflows that are associated with the Platform workflow, see [Platform agentic workflows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/platform-use-cases.md).

