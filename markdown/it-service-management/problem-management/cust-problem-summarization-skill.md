---
title: Activate the problem summarization skill
description: Review and activate problem summarization skill so that users can get a concise overview of a problem record.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/problem-management/cust-problem-summarization-skill.html
release: brazil
product: Problem Management
classification: problem-management
topic_type: task
last_updated: "2026-11-05"
reading_time_minutes: 4
keywords: [Now Assist, Problem management, Agentic AI, generative AI, Gen AI]
breadcrumb: [AI skills in Problem Management, Problem Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Activate the problem summarization skill

Review and activate problem summarization skill so that users can get a concise overview of a problem record.

## About this task

The problem summarization skill uses ServiceNow Otto to summarize a problem record so that teams can quickly understand what is happening.

You can also customize the skill to change the problem fields and related records it reads. You can modify and edit prompts using the AI Skill Kit. Navigate to **All &gt; AI Skill Kit &gt; Home**, and select the required skill. For more information, see [Clone and edit a ServiceNow skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/clone-and-edit-servicenow-skill.md).

## Before you begin

Role required: sn\_nowassist\_admin.nsa\_admin

You need the sn\_skill\_builder.admin role to customize the prompt in the AI Skill Kit.

## Procedure

1.  Navigate to **AI Admin Hub** &gt; **AI Skills**.

2.  In the **Technology** feature group, select **ITSM** from the product list.

3.  Search for the **Problem summarization** tile. \[Omitted image "prob-summ-1.png"\] Alt text: ITSM page for AI skills in Admin Hub

4.  Select **Activate skill**.

5.  Review the summary settings in the **generate-summary** step.

    This step controls how the summary is generated and displayed. By default, the skill is active for the **Problem** table, the default action is **Generate record summary**, and the call to action is **Share**. The **Summarize** button uses the **ai-sparkle-outline** icon and the **secondary** variant. The timeout error message is shown if the summary can't be generated. Select **Save and continue** to go to the next step.

6.  Review the related table metadata in the **Problem related list** step.

    This step lists the related tables whose records add context to the summary. Each row shows a table name and its metadata. To remove a related table, select the X icon for its row. To add one, select the + icon. Select **Save and continue** to go to the next step.

7.  Review the general details of the skill in the **General details** step.

    Review the skill name and description. The product workflow, product name, LLM service, and skill template are filled in from the skill. Select **Save and continue** to go to the next step.

8.  In the **NASK Inputs** step, review the base table.

    The base table for the problem summarization skill is `Problem`. The **is\_base\_table\_mandatory** and **show\_naa\_inputs** options are selected by default. Select **Save and continue** to go to the next step.

9.  Review the input data for the problem summarization prompt.

    Review the base input table and fields that the LLM uses to generate the summary. The skill uses a separate input template for each problem state, and the **New** template is shown first. The templates are **New**, **Assess**, **Root Cause Analysis**, **Fix in Progress**, **Resolved**, and **Closed**.

    1.  Review the base input fields for the selected template.

        The **Input table** is **Problem**, and it can't be changed. For example, the following base input fields are available by default for the **New** template:

        |Input field|Field description|
        |-----------|-----------------|
        |Short description|Brief problem statement summarizing the underlying issue.|
        |Description|Detailed description of the problem, including symptoms and context.|
        |Priority|Severity of the problem based on impact and urgency.|
        |Work notes|Internal triage notes on the problem.|
        |Origin task|The task or change request this problem was originally raised from.|
        |Origin task → Short description|Short description of the originating change.|
        |Origin task → State|The state of the task or change request this problem was originally raised from.|

    2.  Select **Save and continue** to go to the next step.

10. Review the prompt for each problem state.

    The prompt that generates the summary is different for each problem state. To review and edit the prompt, go to the AI Skill Kit. The prompt output is shown for each state in the **Customize prompt output** step.

    1.  Select the state tab to review: **New**, **Assess**, **Root Cause Analysis**, **Fix in Progress**, **Resolved**, or **Closed**.

    2.  Test the output.

        In the **Test output** section, enter a problem record number in the **Choose a record** field, and select **Run Test**. The generated summary shows whether the prompt and inputs you configured are used.

    3.  Select **Save and continue** to go to the next step.

11. Define availability.

    Define how the skill is available to users. By default, the skill is always available.

    1.  Select **Skill is always available**, or select **Customize skill availability** to set the conditions that must be met before the skill is available.

        Selecting **Customize skill availability** displays a condition builder to filter the data further.

    2.  Select **Save and continue** to go to the next step.

12. Define access.

    Define which users can access the skill. The access control list \(ACL\) allows access when the user has one of the roles listed. By default, the skill allows access for users with the **sn\_problem\_read** or **itil** role.

    1.  To change who can use the skill, select the edit icon for the ACL and update the roles.

    2.  Select **Save and continue** to go to the next step.

13. Select display.

    Choose where the problem summarization skill is displayed.

    1.  Turn on the **Display** toggle for each location where the skill should appear:

        -   **In-product desktop**: Shows the problem summarization skill in all ITSM products.
        -   **Servicenow Otto panel**: Shows the problem summarization skill in the ServiceNow Otto panel.
    2.  Select the arrow next to a display option to choose the roles that can use the skill in that location.

    3.  Select **Save and continue** to go to the next step.

14. Review and activate.

    Review the skill configuration. The review page summarizes the input data, availability, metadata, access, and display settings for each state. When you're satisfied, select **Activate** to activate the skill.


