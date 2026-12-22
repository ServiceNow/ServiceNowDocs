---
title: Field service Google Map component setup
description: The component display a Google map with markers to help to visually identify locations of people, tasks, and objects.Define the map settings, google key to access maps and APIs, and map markers of the component with these properties.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/fsm-google-map-component-uib-setup.html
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

# Field service Google Map component setup

The  component display a Google map with markers to help to visually identify locations of people, tasks, and objects.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.fsm-google-map-content-tree"\] Alt text: Image showing fsm google map content tree

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Field service Google Map component properties

Define the map settings, google key to access maps and APIs, and map markers of the  component with these properties.

|Field|Property|Description|
|-----|--------|-----------|
|Map settings|mapSettings|Settings used to generate the Google map|
|Google key|googleKey|Key used too access google map and APIs|
|Selected record ID|selectedRecordId|Record ID of marker to highlight and center on in the map|
|Map markers|mapMarkers|List of objects that need to be displayed on the map|

## Field service Google Map component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the  component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  actions to the data you want to display to your users. Select the event in the list to add one or more event handlers.

### Event descriptions

|Event|Description|
|-----|-----------|
|FSM\_GMAP\#MARKER\_ITEM\_CLICK|Action dispatched when a marked item is clicked|

