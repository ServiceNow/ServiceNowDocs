---
title: Add automations to a privacy assessment template
description: Add automations to a privacy assessment template so that responses automatically create a processing activity and map information objects, controls, and risks to it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/privacy-workspace/add-automations-to-assessment-template.html
release: brazil
product: Privacy Workspace
classification: privacy-workspace
topic_type: task
last_updated: "2026-11-22"
reading_time_minutes: 4
keywords: [automation, screening assessment, processing activity creation, automation\_creator]
breadcrumb: [Configure smart assessments, Configure, Privacy Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Add automations to a privacy assessment template

Add automations to a privacy assessment template so that responses automatically create a processing activity and map information objects, controls, and risks to it.

## Before you begin

Publish the assessment template. You can add automations only to a published template.

Role required: sn\_smart\_imp\_auto.automation\_creator, sn\_privacy.admin

## About this task

An automation turns an assessment response into an action on the processing activity. Each automation holds one or more action sets, and each action set holds the actions to run.

An automation does not change any record while the assessment is open. After a privacy analyst reviews the assessment and marks it as complete, Privacy Management reads the actions that the responses triggered and applies them to the processing activity.

You can add two kinds of action set.

-   **Conditional action set**

    Runs its actions only when a response matches the condition that you set in the **If** field. You build the condition from a question in the template and the response that triggers the action.

-   **Standalone action set**

    Runs its actions without a condition to match. Use it for an action that applies to every completed assessment, such as adding the same comment to each processing activity.


For more information about how Smart Assessment Engine evaluates action sets, see [Post-assessment automations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/smart-assessment-engine/impact-automation.md).

Privacy Management ships conditional automations on the Privacy Screening Assessment \[V4\] template, which you can view from the **Automations** tab of the template.

## Procedure

1.  Navigate to **Workspaces** &gt; **Assessment Workspace**.

2.  Open the published assessment template whose responses you want to automate.

3.  Navigate to the **Automations** tab.

4.  To start a new automation, select **Create Automation**.

5.  Provide a unique name and a description for the automation.

6.  To decide when the actions run, add an action set.

<table id="choicetable_action_set"><thead><tr><th align="left" id="d365335e188">

Option

</th><th align="left" id="d365335e191">

Description

</th></tr></thead><tbody><tr><td id="d365335e197">

**Run the actions when responses match specified conditions**

</td><td>

1.  Select **Add conditional action set**.
2.  Select **If** and then select **+New condition set**.
3.  Select a question from the template and the response that triggers the actions. For more information, see [Condition builder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/c_ConditionBuilder.md).
4.  Select **Save**.
 **Note:** You can select **+New condition set** again to add more conditions.

</td></tr><tr><td id="d365335e243">

**Run the actions every time the assessment is completed**

</td><td>

Select **Add standalone action set**.

</td></tr></tbody>
</table>7.  To define what the action set does, select **Set actions**.

8.  Select the action to run in the **Action type** field.

    Based on the selected action type, new fields appear requiring additional details. For information on each action type, see [Automation action types for privacy assessments](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/r-privacy-automation-action-types.md).

9.  To specify which record to update, select a value in the **Privacy task record** field.

    Values are grouped as Scope based and Response based. Scope based values take the record that the assessment was sent from, such as an entity. Response based values take a question response, so the record comes from what the responder selected.

10. Complete the additional fields for the action type that you selected, and select **Close**.

11. To add more actions to the same action set, repeat the steps for selecting an action type and completing its fields.

12. Select **Activate**.

13. Acknowledge the disclaimer and select **Activate**.

    The automation is now activated, and a confirmation message is displayed. When the assessor submits the assessment, the automation that you set up is executed.


## Result

When the privacy manager closes a screening assessment as complete, the enabled automations run against the responses, and the processing activity and its mappings are created.

## What to do next

For more information about changing the rules that create the processing activity, see [Write a processing activity script](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/configure-a-processing-activity-script.md).

Publishing a new version of a template does not carry over the enabled state of the automations on the previous version. Enable the automations again on the new version. For more information, see [Update a privacy assessment template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/create-new-smart-asmt-version.md).

-   **[Automation action types for privacy assessments](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/r-privacy-automation-action-types.md)**  
Fields to complete for each action type that you can add to an action set on a privacy assessment template.

**Parent Topic:**[Configuring smart assessments for Privacy Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/configure-smart-assessments-prm.md)

