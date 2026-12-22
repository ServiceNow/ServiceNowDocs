---
title: Customize a ServiceNow Otto for Field Service Management \(FSM\) work order task summarization skill
description: As an admin you can clone the Work order task summarization skill, then access the skill in the Now Assist skill kit, and update the prompts.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/work-order-management/cust-now-assist-fsm-wot-summarization-skill.html
release: brazil
product: Work Order Management
classification: work-order-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 6
breadcrumb: [Customizing a skill, Configure ServiceNow Otto for Field Service Management \(FSM\), Set up work orders and tasks, Configure, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Customize a ServiceNow Otto for Field Service Management \(FSM\) work order task summarization skill

As an admin you can clone the Work order task summarization skill, then access the skill in the Now Assist skill kit, and update the prompts.

## Before you begin

Role required: admin

## About this task

From the AI Admin Hub console, you can select the input tables, related lists, and fields for each input template of the work order task summarization skill.

## Procedure

1.  Navigate to **All** &gt; **AI Admin Hub** &gt; **AI Skills**.

2.  Select **Customer**, then select **FSM** to view the skills for the ServiceNow Otto for FSM features.

3.  Activate and copy the ServiceNow Otto for FSM work order task summarization skill for customization.

    1.  On the work order task summarization feature card, select **View details**.

    2.  In the All available skills section, locate the work order task summarization skill and select **Activate skill**.

        You can choose to make a copy of the skill before activating it.

    3.  Change the **Application scope** to **Global**, or to an application that you want to activate the skill in.

        The copied skill in only available the selected scope. For more information about application scopes, see [Application scope](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/c_ApplicationScope.md).

    4.  Select the more actions icon \[Omitted image "more\_actions.png"\] Alt text: More Options icon for the skill, then select **Make a copy**.

        **Note:** You can only duplicate a work order task summarization skill or the KB generation skill. The fields for the skills that you can’t duplicate have read-only values.

        A guided setup leads you through the configuration of the general details, input, availability, display, review, and activation of the customized skill. When you complete the entire walk-through, the skill is activated.

4.  In the General details step, fill in the fields.

    For information about the inputs and triggers for each skill, see [Skill inputs for ServiceNow Otto for Field Service Management \(FSM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/work-order-management/now-assist-fsm-skill-inputs.md).

    1.  Enter a name and description for the skill.

    2.  Select **Save and continue** to go to the next step.

5.  Choose input data.

    Configure the base input table fields and related lists for the different input templates \(New, Work In Progress, and Closed states\) for the skill.

    Each skill relies on a base input table and input fields with descriptions to provide context for the Now LLM Service to generate a response.

    Select only those related tables that are offered with the base system as part of the input data.

    1.  For each input template state \(New, WIP, and Closed\), select **+New base input field field** and configure the base input table fields.

        Add multiple base input fields if more inputs are needed.

        \[Omitted image "now-assist-wot-summ-skill-view-input.png"\] Alt text: Choose input data screen that contains the input tables and fields to define the prompt.

        The following table lists the base input table fields and descriptions, including a relevant example.

<table id="table_c53_vp5_dbc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Base input field

</td><td>

Field in the Work order task table whose value this skill uses in its response.

 For example, `Short description`.

</td></tr><tr><td>

Field description

</td><td>

Description of the base input field value.

 For example, `Short description of work order task, provides quick info about the work order task.`

</td></tr></tbody>
</table>    2.  For each input template state \(New, WIP, and Closed\), configure the rule conditions by using the condition builder to filter the data further.

        The rule conditions determine when the input template is used. By default, the record state determines the input template that the Now LLM Service uses.

        You can build the condition out further by selecting **+New condition set** and configuring additional parameters.

        The following table lists the input template states.

        |State|Description|
        |-----|-----------|
        |New|State is New.|
        |WIP|State is Work in Progress.|
        |Closed|State is Closed.|

    3.  For each input template state \(New, WIP, and Closed\), select **+New data source** to configure the additional related table, activity streams, and relationships as needed.

        Adding the input data sources, such as the related tables, activity streams, and relationships provides more context to the Now LLM Service.

        You can also add the rule conditions to these additional related table, activity stream, and relationship data sources.

        \[Omitted image "now-assist-wot-summ-skill-view-input-2.png"\] Alt text: Choose additional input data screen that contains the input tables and fields to define the prompt.

        The following table lists the data sources you can add to the input data.

<table id="table_wc1_wt5_dbc"><thead><tr><th>

Data source

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Related Table

</td><td>

Fields for a related list:

-   Select related input table
-   Related table field
-   Field description
 Configuring the related table fields follows the same format as the base input table fields in the Choose input step.

</td></tr><tr><td>

Activity: Email

</td><td>

Email that is attached to the work order task in the work order task summarization.

</td></tr></tbody>
</table>    4.  Select **Save and continue** to go to the next step.

6.  Customize the prompt.

    Evaluate the prompt utilized for each input template to confirm it meets your expectations. To review and modify the prompt, you can visit the Now Assist Skill Kit.

    1.  For each input template state \(New, WIP, and Closed\), select a work order task record in the Test response section.

    2.  Test the prompt response output format by selecting **Run Test**

        The following table lists the mandatory prompt headers.

<table id="table_av3_xhw_2bc"><thead><tr><th>

Input template state

</th><th>

Mandatory prompt header

</th></tr></thead><tbody><tr><td>

New

</td><td>

Issue

</td></tr><tr><td>

Work in progress

</td><td>

-   Issue
-   Key Actions Taken


</td></tr><tr><td>

Closed

</td><td>

-   Issue
-   Key Actions Taken
-   Resolution


</td></tr></tbody>
</table>    3.  Select **Edit prompt in Now Assist Skill Kit** to make necessary changes to the prompt in the Now Assist Skill Kit.\[Omitted image "now-assist-wot-summ-skill-cust-prompt.png"\] Alt text: Edit prompt screen to modify prompts in the Now Assist Skill Kit.

    4.  Select **Save and continue** to go to the next step.

7.  Define availability.

    Define how the skill will be available to users.

    1.  Configure the skill to be available to users, or select the conditions that must be met before the skill is available.

        Selecting **Customize skill availability** displays a condition builder to filter the data further.

    2.  Select **Save and continue** to go to the next step.

8.  Define access.

    Define which users who can access the skill and what roles are applied to the skill.

    1.  In the User access - Access Control List \(ACL\) section, specify the roles that can access the skill.

    2.  In the Role restrictions to skill section, specify what roles are used to restrict access to resources.

        For example, entering `wm_read` restricts the skill to resources \(like tables and APIs\) that the wm\_read role can access.

9.  Select display.

    Configure where to display the work order task summarization.

    1.  Select either **In-product**, or **Now Assist panel**.

        -   **In-product**: When selected, Now Assist skills are displayed in all FSM products \(on forms and in workspaces\).

            For the skills that appear in-product, select the down arrow to identify the roles that can use the skill.

        -   **Now Assist panel**: When selected, Now Assist skills are available in the Now Assist panel.

            If you don't see this option, you must activate the Now Assist panel. For more information, see [Activate the ServiceNow Otto panel standard chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/activate-now-assist-panel.md).

            For the skills that appear in the Now Assist panel, select the down arrow to identify the roles that can use the skill.

    2.  Select **Save and continue** to go to the next step.

10. Review and activate.

    Review your choices and select **Activate** to complete the skill customization.

    You can now select **Summarize** from a work order task record and generate the custom work order task summary.


