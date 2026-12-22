---
title: Field service popover component setup
description: component displays additional content for an object in a popover in the field service pages.Define the headings, field data objects, and the header actions objects of your component with these properties.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/fsm-popover-content-component-uib-setup.html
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

# Field service popover component setup

 component displays additional content for an object in a popover in the field service pages.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see . For instructions on using the content tree, see [UI Builder tutorial](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-tutorial.md).

    \[Omitted image "image.fsm-popover-content-content-tree"\] Alt text: Image showing FSM Popover Content content tree

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Field service popover component properties

Define the headings, field data objects, and the header actions objects of your  component with these properties.

|Field|Property|Description|
|-----|--------|-----------|
|Heading|heading|Title of the card or the popover|
|Subheading|subheading|Subtitle of the card or the popover|
|Field data object|popoverFieldData|List of field values that are displayed on the card or the popover|
|Header actions object|headerActions|Card or popover actions and overflow actions displayed in the card or popover header|
|Context data object|contextData|Optional contextual data used in action payloads|
|Width|width|Width of the label value pair table in popover|

## Field service popover component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the  component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  actions to the data you want to display to your users. Select the event in the list to add one or more event handlers.

### Event descriptions

|Event|Description|
|-----|-----------|
|SN\_FSM\_POPOVER\#ACTION\_CLICKED|Action dispatched when the card is clicked|
|SN\_FSM\_POPOVER\#OVERFLOW\_ACTION\_CLICKED|Action dispatched when the overflow action is clicked|
|DECLARATIVE\_ACTION|Action dispatched when the declarative action is clicked|

