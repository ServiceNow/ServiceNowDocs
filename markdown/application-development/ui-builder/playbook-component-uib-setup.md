---
title: Playbook component setup
description: The component provides fulfillers a way to visualize and interact with business process workflows in real time, via a simple, task-oriented view.Configure the with these properties.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/playbook-component-uib-setup.html
release: brazil
product: UI Builder
classification: ui-builder
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [UIB Setup Information, UI Builder, Builder library, Developing your application, Classic app development, Building applications]
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
---

# Playbook component setup

The  component provides fulfillers a way to visualize and interact with business process workflows in real time, via a simple, task-oriented view.

## Before you begin

Role required: admin or ui\_builder\_admin

Make sure you are in the application scope containing a playbook.

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.playbook-content-tree"\] Alt text: Playbook content tree

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Playbook component properties

Configure the  with these properties.

|Field|Property|Description|
|-----|--------|-----------|
|Parent table|parentTable|Parent table containing a playbook.|
|Parent Sys ID|parentSysId|Sys ID of the parent record containing the playbook.|
|Playbook Experience|playbookExperienceId|Playbook Experience that the playbook should use. This will default to the Global Playbook Experience.|
|User ID|workspaceUserId|Current user ID to use with filtering and assignment.|
|Compact Mode|condensedMode|Option to display the playbook compact mode.|

## Playbook component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the  component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  actions to the data you want to display to your users. Select the event in the list to add one or more event handlers.

### Event descriptions

|Event|Description|
|-----|-----------|
|Preview Record|Action dispatched to preview a record.|
|Add Notifications|Action dispatched once the field declarative action execution has completed. This action is only dispatched when the record contains fields with field decorators.|

