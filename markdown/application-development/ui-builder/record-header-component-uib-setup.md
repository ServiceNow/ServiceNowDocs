---
title: Record Header component setup
description: The displays record metadata that enables access to important fields from the record without having to search in the form.Configure the tables, values, and header images for your with these properties.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/record-header-component-uib-setup.html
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

# Record Header component setup

The  displays record metadata that enables access to important fields from the record without having to search in the form.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.record-header-content-tree"\] Alt text: content tree.

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Record Header component setup

Configure the tables, values, and header images for your  with these properties.

|Field|Property|Description|
|-----|--------|-----------|
|Table|table|Table name for the record header.|
|Sys ID|sysId|Sys ID for the record header.|
|Primary value|primaryValue|Title that displays on the first row.|
|Subheading|subHeadingValue|Value shown as subheading under header.|
|Secondary values|secondaryItems|Array of key and value pairs for subtitles.|
|Header image|headerImageItem|Header item that describes image details.|
|Hide Tags|hideTagsValue|Option to disable the tags icon.|

## Record Header component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the  component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  actions to the data you want to display to your users. Select the event in the list to add one or more event handlers.

|Event|Description|
|-----|-----------|
|Preview Record|Action dispatched to preview a record.|

