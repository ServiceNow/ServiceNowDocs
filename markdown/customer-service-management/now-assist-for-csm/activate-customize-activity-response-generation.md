---
title: Activate activity response generation
description: Turn on the activity response generation skill so agents can draft case comments and work notes quickly. Then choose which quick actions and refine options appear in each field.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/now-assist-for-csm/activate-customize-activity-response-generation.html
release: brazil
product: Now Assist for CSM
classification: now-assist-for-csm
topic_type: task
last_updated: "2026-11-17"
reading_time_minutes: 3
keywords: [generative AI, generative AI for Customer Service Management, activity response generation, ServiceNow Otto]
breadcrumb: [Activity response generation, Activate ServiceNow Otto Skills, Configure, ServiceNow Otto for CSM, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Activate activity response generation

Turn on the activity response generation skill so agents can draft case comments and work notes quickly. Then choose which quick actions and refine options appear in each field.

## Before you begin

The ServiceNow Otto for Customer Service Management \(CSM\) plugin \(sn\_csm\_gen\_ai\) is installed.

Role required: admin

Agents who use the skill need the sn\_customerservice\_agent or sn\_customerservice.consumer\_agent role.

## About this task

Activity response generation adds a sparkle icon to the **Additional comments** and **Work notes** fields on case records. When an agent selects the icon, a menu of quick actions appears. The skill generates a draft that the agent can edit, shorten, expand, or rewrite in a different tone before posting it.

The skill applies to the Case \[sn\_customerservice\_case\] table and all tables that extend it. The quick actions available depend on the field, so customer-facing comments and internal work notes stay appropriate for their audience.

|Quick action|What it generates|Additional comments|Work notes|
|------------|-----------------|-------------------|----------|
|Acknowledge task|Confirms receipt of the issue, or asks the requester for more details|Yes|No|
|Post response|Replies to the most recent open questions in the activity stream|Yes|Yes|
|Summarize actions taken|Summarizes the work done on the case so far, useful for handoffs|Yes|Yes|
|Follow up|Nudges the requester or another agent about a pending item|Yes|Yes|

To build each draft, the skill reads the case short description, description, state, priority, and recent comments and work notes. It also reads emails in the activity stream, excluding system emails. Summaries created with Summarize actions taken are excluded from the input for this and other skills to avoid skewing later results.

## Procedure

1.  Navigate to **All** &gt; **AI Admin Hub** &gt; **AI Skills**.

2.  Select the **Customer** workflow, and then select **CSM**.

3.  Find the Activity response generation skill and select **Activate skill**.

    The guided setup opens. A check mark next to each step shows whether its setup is complete, partially complete, or incomplete. After you finish a step, select **Save and continue** to move forward, or **Back** to return to a previous step.

4.  On the **General details** step, review the name, description, and details of the skill.

    These details are shown for reference and can't be edited.

5.  On the **Choose input** step, review the input table and fields the skill uses to build its prompts.

    |Input|Value|
    |-----|-----|
    |Input table|Case \[sn\_customerservice\_case\]|
    |Input fields|Description, Short description, Additional comments, Work notes, State, Priority|

    You can't change the input data source.

6.  On the **Define access** step, choose the roles that can use the skill.

    By default, sn\_customerservice\_agent and sn\_customerservice.consumer\_agent appear on this step and on the **Select display** step.

    |Scenario|Behavior|
    |--------|--------|
    |No changes made|Default roles \(sn\_customerservice\_agent and sn\_customerservice.consumer\_agent\) automatically appear in both **Define access** and **Select display**|
    |Custom roles existed before upgrade|Updated automatically by system script|
    |New roles created after upgrade|Must be manually added to both **Define access** and **Select display**|

    On the **Select display** step, you can only choose roles you added on the **Define access** step. A role you add here isn't active until you also select it on **Select display**.

7.  On the **Select display** step, turn on **In-product desktop** so the skill appears on forms and workspaces.

    Confirm the roles you selected on the previous step.

8.  Select **Review and activate** and review your settings.

9.  Select **Activate**.

    The skill is turned on for agents. A success message appears with options to return to CSM or **Go to the Otto context menu**. The base system ships with Case context menu settings already active and extended tables pre-enabled for the default activity response generation skill.


## Result

Agents with the required role see the sparkle icon in the **Additional comments** and **Work notes** fields on case records. The **Additional comments** menu shows all four quick actions. The **Work notes** menu shows Post response, Summarize actions taken, and Follow up.

## What to do next

Track adoption on the Activity response generation dashboard, available from the skill performance view in AI Admin Hub. It shows acceptance rate, usage trend, daily active users, and feedback.

Customize fields for activity response generation.

Pair this skill with Resolution notes generation, Suggested steps generation, and KB generation to cover the full case life cycle.

