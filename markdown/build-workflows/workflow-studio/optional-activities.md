---
title: Optional activities
description: Enable your agents and fulfillers to add additional activities as they go through a playbook.As a Playbooks administrator, add an optional activity to a playbook that Playbook Experience agents can choose to add and complete during the playbook runtime.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/build-workflows/workflow-studio/optional-activities.html
release: zurich
product: Workflow Studio
classification: workflow-studio
topic_type: concept
last_updated: "2026-11-06"
reading_time_minutes: 3
breadcrumb: [Stages and activities, Building playbooks, Use, Workflow Studio, Build workflows]
---

# Optional activities

Enable your agents and fulfillers to add additional activities as they go through a playbook.

## How optional activities work

Admins enable and add optional activities in the Playbooks designer, while agents add and complete optional activities in Playbook Experience. For more information about optional activities in Playbook Experience, see [Add an optional activity to a playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/build-workflows/workflow-studio/playbook-add-optional-activity.md).

The flow of working with optional activities:

1.  Turn on and add optional activities to a playbook in Workflow Studio.
2.  Optional activities are configured like other activities. For more information, see [Add and configure an activity in a playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/build-workflows/workflow-studio/add-configure-activity.md).
3.  Agents add optional activities in Playbook Experience.

## Optional activities in a change request playbook

A playbook for a change request can include two optional activities. A global optional activity escalates the change to the CAB chair at any point in the run. A stage-specific optional activity requests more information from the requester while the review stage is active. The agent adds either activity only when a particular change calls for it.

**Parent Topic:**[Stages and activities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/build-workflows/workflow-studio/process-automation-designer-lanes-activities.md)

**Related topics**  


[Add and configure a stage in a playbook]()

[Activity definitions]()

[Add and configure an activity in a playbook]()

[Use AI agent as an activity]()

[Use an AI skill as an activity]()

[Automation Assets]()

[Start with delay input properties]()

[Decision activities]()

[Decision stages]()

[Questionnaire activity]()

[Parallel branches]()

[Add dynamic inputs to an activity]()

## Configure an optional activity

As a Playbooks administrator, add an optional activity to a playbook that Playbook Experience agents can choose to add and complete during the playbook runtime.

### Before you begin

Role required: playbook.admin or pd\_author

### About this task

\[Omitted video\] Description: Configure an optional activity

### Procedure

1.  Navigate to **All** &gt; **Process Automation** &gt; **Workflow Studio** &gt; **Playbooks**.

2.  Open the playbook that you want to add an optional activity to.

3.  Switch to **Board view**.

    \[Omitted image "board-view.png"\] Alt text: Toggle for Diagram and Board views

4.  In the upper right-hand corner, toggle on **Optional activities**.

    \[Omitted image "optional-activities.png"\] Alt text: Toggle on Optional activities

    The optional activities swimlane view opens.

5.  Add optional activities.

    1.  Select **Add global optional activity** so an agent can add the activity anywhere in the playbook.

    2.  Select **Add optional activity** so an agent can add the activity within a specific stage.

    3.  In the mini-picker, search for the activity by typing in the search bar.

    4.  Select the activity you want to add from the search results to add it as an activity.

6.  Configure your activity the way that you would configure a regular activity.

    For more information, see [Add and configure an activity in a playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/build-workflows/workflow-studio/add-configure-activity.md).


### What to do next

Agents can now add this activity while the playbook is running in Playbook Experience. For more information, see [Add an optional activity to a playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/build-workflows/workflow-studio/playbook-add-optional-activity.md).

