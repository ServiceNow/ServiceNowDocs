---
title: Nested Comments component setup
description: The component enables users to leave feedback on a piece of content.Configure the comments, actions, and display for the component.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/nested-comments-component-uib-setup.html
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

# Nested Comments component setup

The  component enables users to leave feedback on a piece of content.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.nested-comments-config-content-tree"\] Alt text: Nested Comments component in the content tree

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Nested Comments component properties

Configure the comments, actions, and display for the  component.

|Field|Property|Description|
|-----|--------|-----------|
|Comments|comments|Array of comments to display.|
|Actions|actions|Array of supported comment actions.|
|Reaction label|reactionLabel|Label of reaction to be used. This field is automatically set to **like**.|
|Reaction icon|reactionIcon|Icon of reaction to be used. This field is automatically set to **Thumbs Up Outline**.|
|Initial display count|initialDisplayCount|Number of comments to display on first load. This field is automatically set to 3.|
|Indentation limit|indentationLimit|Limit on indentation for nested comments. The maximum value is 7. This field is automatically set to 3.|

## Nested Comments component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the Recommended Actions component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the Recommended Actions events to the data you want to display to your users. Select the event in the list to add one or more event handlers.

### Event description

|Event|Description|
|-----|-----------|
|Comment submitted|User submits a comment.|
|Action submitted|User submits a comment action.|
|Reaction toggled|User toggles a reaction.|

