---
title: Platform Process task closure agentic workflow
description: The Process task closure agentic workflow reviews open tickets to identify ones eligible for closure, then guides a human agent through reviewing and closing.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/task-closure.html
release: australia
topic_type: concept
last_updated: "2026-10-27"
reading_time_minutes: 7
keywords: [task closure]
breadcrumb: [Platform agentic workflows, Agentic workflows, AI assets, Enable AI experiences]
---

# Platform Process task closure agentic workflow

The Process task closure agentic workflow reviews open tickets to identify ones eligible for closure, then guides a human agent through reviewing and closing.

## Process task closure overview

The Process task closure agentic workflow screens open tickets by priority, sentiment, age, and status to flag which are eligible for closure. After the list is determined, the agentic workflow then walks a human agent through each eligible ticket. Each ticket appears as a card showing its key details and a link to the full ticket for review. When closing a ticket, human agents can elect to add a customer-facing update, create a knowledge article if none exists, or generate task reports. If a ticket lacks resolution notes, the workflow can draft them automatically before a final closure confirmation, and it wraps up with a summary of every ticket's outcome. This keeps human agents in control while cutting the manual work of reviewing and documenting ticket closures.

By default, you can enable the agentic workflow so it is accessible in the ServiceNow Otto panel. Optionally, you can add triggers or UI actions to allow users to invoke the agentic workflow in other ways. See [Select channels and access](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/channels-access-aw-new.md) and [Add a trigger](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/add-trigger-aw-new.md) for more information.

The agents and tools that are associated with the agentic workflow are provided by AI applications. If you want to change this agentic workflow, you must [duplicate it](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/clone-ai-asset-new.md), make adjustments, and activate the duplicated version instead.

**Note:** Depending on your license, you will have access to certain application features, generative AI skills, agentic workflows, and AI agents. For more information, see [ServiceNow product tiers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-native-sku-overview.md).

## Sample utterance

After the workflow has been activated in AI Agent Studio, enter these or similar phrases in the ServiceNow Otto panel to trigger the workflow. You must have the sn.now\_assist\_panel\_user role to run the workflow. You can also run this workflow on the Testing page of AI Agent Studio with the same utterance in the Task field if you have the sn.aia\_admin role.

-   Close my tasks
-   Close all tickets
-   Process task closure

## Prerequisites and setup

To access this workflow, you must have ServiceNow Otto for Platform installed on your instance, which you can get if you install any other AI application.

## Role filtering

Role required: sn\_uxc\_gen\_ai.task\_closure\_workflow

Agentic workflows and their AI agents use [role masking](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/implement-aias-security-new.md) to determine which users can access them. Ones installed with your applications have specific roles that come included with the application. If you select **Users with specific roles** for user access, you must configure the security controls to include these roles. For the instructions to change the security controls, see [Define security controls for an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/define-sec-controls-aw.md).

In the data access settings, you must also add the necessary roles to enable reading of the tables for the records you want to close. For example, you can add the itil role to the agentic workflow's list of approved roles so that it can access incident records.

## Additional configuration

The Now Assist Skill Config \[sn\_nowassist\_skill\_config\] record for **Task Closure Skill Config** contains one Now Assist Skill Config Var Set \[sn\_nowassist\_skill\_config\_var\_set\]:

**Task Closure Eligibility Agent**: Settings for which tasks are eligible for closure, how much activity history the agentic workflow considers, and the state that tasks are set to when closed.

To change the settings in the Var Set, do the following while in the Platform AI Agents and Skills scope:

-   Go to the Now Assist Skill Config \[sn\_nowassist\_skill\_config\] table.
-   Open the record named **Task Closure Skill Config**.
-   In the Now Assist Skill Config Var Set related list, select **Process task closure configuration**.
-   Edit the variable values.
-   Save or update the record.

<table><thead><tr><th>

Config field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Closure state

</td><td>

Value of the state that the task should be set to after confirmation and approval of task closure.

 Consult your table's **State** field entry on the Dictionary \[sys\_dictionary\] table for the value.

 Default:

 -   task: 3 \(Closed Complete\)
-   incident: 7 \(Closed\)
-   problem: 7 \(Closed\)
-   change\_request: 3 \(Closed\)

</td></tr><tr><td>

Eligibility state

</td><td>

Value of the state of tasks eligible for closure.

 Default:

 -   task: 2 \(In Progress\), 6 \(Resolved\)
-   incident: 2 \(In Progress\), 3 \(On Hold\), 6 \(Resolved\)
-   problem: 2 \(Assess\), 3 \(Root Cause Analysis\), 4 \(Fix In Progress\), 6 \(Resolved\)
-   change\_request: -4 \(Assess\), -2 \(Scheduled\), -1 \(Implement\), 0 \(Review\)

</td></tr><tr><td>

Activity Journal Fields

</td><td>

Fields that count as valid activity for the agentic workflow to consult when determining eligibility.

 Activity notices for field changes \(such as when a task changes from **Ready** to **Work in progress**\) are filtered out of consideration.

 Default: work\_notes,comments

</td></tr><tr><td>

Activity Limit

</td><td>

Number of activities consulted for eligibility consideration.

 If the total number of activities on a task exceeds the activity limit, the most recent activities are used.

 Default: 10

</td></tr><tr><td>

Eligibility Limit

</td><td>

Number of tickets to consider for closure.

 If the total number of tickets assigned to an agent exceeds the elgibility limit, the most recent tickets are evaluated.

 Default: 10

</td></tr></tbody>
</table>## Accessing the Process task closure agentic workflow

To access the agentic workflow in AI Agent Studio:

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Agentic Solutions**.
2.  Select the **Agentic workflows** tab.
3.  Select **Process task closure**.

The first step of the guided setup includes a complete list of included AI agents. Selecting the name of an AI agent opens it in a new browser tab, where you can see the full description, role, list of steps, and tools. Tools are displayed in the second step of the AI agent guided setup, Add tools and information.

## In-product agentic AI and UI actions

By default, after the agentic workflow is activated, it is accessible in the ServiceNow Otto panel.

To enable users to access agentic workflows with UI actions, you can open the agentic workflow in AI Agent Studio and navigate to the **Select channels and access** step. You can select a UI action as a possible way to access the workflow.

If you don't see your UI actions after configuring it in AI Agent Studio, ensure that the property **com.glide.agentic\_processes\_view.enabled** is set to `true`. See [Enable the in-product experience for agentic AI processes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/enable-inproduct-aia.md).

## Testing the Process task closure agentic workflow

You can manually test an agentic workflow execution or access on the Testing page of AI Agent Studio if you have the sn.aia\_admin role and all other roles configured [in the security controls](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/define-sec-controls-aw.md). Start a manual test, select a test type and the name of the workflow, and use utterances in the Task field like the following samples. See [Test an agentic workflow execution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/test-aia-use-case.md).

If you want to evaluate the agentic workflow over many different execution logs, run an [automated evaluation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/execute-aia-eval.md).

## AI agents used in the Process task closure agentic workflow

The following table lists the agents that are used in the Process task closure agentic workflow.

**Important:** In the Define availability step of each AI agent's guided setup, make sure that the Status toggle is enabled to activate the AI agent.

|AI agent name|AI agent description|Role required|
|-------------|--------------------|-------------|
|Task Closure Eligibility AI Agent|Evaluates task to possible closure based on the same criteria as the workflow overall.|sn\_uxc\_gen\_ai.task\_closure\_workflow|

## Other Platform agentic workflows

For more information on other agentic workflows that are associated with the Platform workflow, see [Platform agentic workflows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/platform-use-cases.md).

