---
title: Questionnaire activity
description: Collects inputs from a user during a playbook run to use later in the playbook.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/build-workflows/workflow-studio/questionnaire-activity.html
release: zurich
product: Workflow Studio
classification: workflow-studio
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 6
breadcrumb: [Stages and activities, Building playbooks, Use, Workflow Studio, Build workflows]
---

# Questionnaire activity

Collects inputs from a user during a playbook run to use later in the playbook.

The questionnaire activity replaces the Collect User Data activity, but does not require you to create a data definition. Use the questionnaire activity if:

-   You don't have a table already,
-   You don't need to run reports on the collected data,
-   And you don't need to use the data outside of the playbook.

If you already have a table to store the collected data, use the [User Form activity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/build-workflows/workflow-studio/user-form-activity.md).

## Roles and availability

This activity is available as a common activity. Users with the admin, playbook.admin, or pd\_author can add this activity to a playbook.

During a playbook run, you can use data definitions to potentially:

-   Collect a shipping address, then reference the address when generating a shipping label.
-   Ask the user "yes" or "no" questions, and determine subsequent activities based on the user's responses.

## Common properties

These properties are common to all to activities in Playbooks.

Open the activity properties panel and configure your activity to add values for the following inputs. If the input value varies, use the pill-picker to show where to get the value. To learn more about the pill-picker, see [Dot-walking examples](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/platform-user-interface/dot-walking-examples.md).

<table id="table_ajt_sr3_plb"><thead><tr><th>

Input

</th><th>

Type

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Label

</td><td>

String

</td><td>

Title to display as activity and playbook card.

</td></tr><tr><td>

Description

</td><td>

String

</td><td>

Information to display about activity usage or outcome.

</td></tr><tr><td>

Run condition

</td><td>

Condition Builder

</td><td>

Conditions that must be met to run an activity or stage. You can use data from prior activities to build conditions.**Note:** Select **Show additional options** to see this field.

</td></tr><tr><td>

Start Rule

</td><td>

Choice

</td><td>

Under **Schedule** &gt; **Start Rule**, select a start rule for when the activity should start running:-   **When stage starts**: The activity starts running as soon as its stage starts running.
-   **After specific activities**: The activity starts running after specified activities have finished running. You can select one more activities from the available activities. By default, the previous activity is selected.

</td></tr><tr><td>

Start with delay

</td><td>

True/False

</td><td>

Option to wait for a duration of time before running an activity or stage. When enabled, this input displays the [Start with delay input properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/build-workflows/workflow-studio/start-with-delay-properties.md).**Note:** Select **Show additional options** to see this field.

</td></tr></tbody>
</table>## Questionnaire

In the **Questionnaire** tab, you can:

-   Add questions for agents to respond to,
-   Edit existing questionnaires.

To learn more about adding or configuring questions, see [Create a new questionnaire](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/build-workflows/workflow-studio/create-questionnaire.md).

## Required questions and skipping

Runtime users can skip a questionnaire activity. Skip is an activity-level operation, while required is a question-level setting, so marking a question as required doesn't hide or disable Skip.

Required questions are validated when a user submits the questionnaire, not when they skip it. If a user skips the activity, nothing is submitted and no validation runs. A questionnaire displays as read-only if it has no submit action. An action counts as a submit action when **Form fields required** is selected on it.

To require that users complete a questionnaire, override the activity's buttons and delete the Skip action:

1.  Open the activity in the Playbooks and select the **UI Layout** tab.
2.  In the **Buttons** section, select **Override buttons from the activity definition**.
3.  Read the confirmation dialog and select **Override buttons**.

## Inputs

Many of these inputs are common to activities in Playbooks.

After configuring the required inputs for your activity, you can also choose to configure additional inputs. In the side panel, select **Show additional options** to display these advanced inputs. For more information, see [Activity experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/build-workflows/workflow-studio/activity-definitions.md).

<table><thead><tr><th>

Input

</th><th>

Type

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Assignment Group for this Process Step

</td><td>

Reference.Group \[sys\_user\_group\]

</td><td>

Assignment group allowed to perform this playbook activity. If you don't set any values for **Assignment Group** or **Assigned To**, any user can read and edit the collected data. The Assignment group and Assigned to fields limit who has access to do so. To specify only individual users, use the **Assigned To** field. The same users do not need to be specified in both fields.**Note:** By default, these fields are mapped to the **Assignment Group** and **Assigned To** fields of the trigger record. This means that users assigned to work on the parent record have access to submit, view and edit the collected data by default.

</td></tr><tr><td>

Assigned to this Process Step

</td><td>

Reference.User \[sys\_user\]

</td><td>

User allowed to perform this playbook activity. If you don't set any values for **Assignment Group** or **Assigned To**, any user can read and edit the collected data. The Assignment group and Assigned to fields limit who has access to do so. To specify only individual users, use the **Assigned To** field. The same users do not need to be specified in both fields.**Note:** By default, these fields are mapped to the **Assignment Group** and **Assigned To** fields of the trigger record. This means that users assigned to work on the parent record have access to submit, view and edit the collected data by default.

</td></tr></tbody>
</table>## Outputs

These outputs can provide data to other activities in your playbook. The outputs are available in the **Automation** tab and you can access this data as activity inputs when you configure your activity:

|Output|Type|Description|
|------|----|-----------|
|Record|Reference.Flow Data|Reference to record containing collected data. Use the pill-picker to dot-walk to **Outputs** &gt; **Record** &gt; **Vars** to see all collected data. To learn more about the pill-picker, see [Dot-walking examples](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/platform-user-interface/dot-walking-examples.md).|

-   **[Create a questionnaire](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/build-workflows/workflow-studio/create-questionnaire.md)**  
Create and insert a new questionnaire for agents to respond to.

**Parent Topic:**[Stages and activities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/build-workflows/workflow-studio/process-automation-designer-lanes-activities.md)

**Related topics**  


[Add and configure a stage in a playbook]()

[Activity definitions]()

[Add and configure an activity in a playbook]()

[Use AI agent as an activity]()

[Use an AI skill as an activity]()

[Automation Assets]()

[Start with delay input properties]()

[Optional activities]()

[Decision activities]()

[Decision stages]()

[Parallel branches]()

[Add dynamic inputs to an activity]()

