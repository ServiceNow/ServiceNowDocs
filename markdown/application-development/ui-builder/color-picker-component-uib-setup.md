---
title: Color picker component setup
description: allows users to select desired color. It comes with the swatches, list, and palette views.Configure the tabs, buttons, borders, and color options for with these properties.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/color-picker-component-uib-setup.html
release: brazil
product: UI Builder
classification: ui-builder
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [UIB Setup Information, UI Builder, Builder library, Developing your application, Classic app development, Building applications]
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
---

# Color picker component setup

 allows users to select desired color. It comes with the swatches, list, and palette views.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A label makes finding the  easier in a large list of components. For instructions on using the content tree, see . For instructions on using the content tree, see .

    \[Omitted image "image.color-picker-content-tree"\] Alt text: Component with label displayed in the content tree

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Color picker component properties

Configure the tabs, buttons, borders, and color options for  with these properties.

|Field|Property|Description|
|-----|--------|-----------|
|Include Tabs|includeTabs|List of tab names displayed in the order they are declared inside the array.|
|Include Buttons|includeButtons|List of buttons to be displayed. The **Cancel** button always appears before the **Save** button.|
|Default Colors|palette|List of color objects to be displayed in the swatches and list views.|
|Selected Color|selectedColor|The hexadecimal value of the selected color. Eight-digit hexadecimal color codes are supported.|
|Show Borders|showBorders|Indicates whether the color picker appears with borders on all sides or not.|
|Show Custom Colors|showCustomColors|Indicates whether custom colors functionality is enabled or not.|
|Custom Colors|customColors|List of color objects to be displayed in the custom colors section.|

## Color picker component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the  component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  actions to the data you want to display to your users. Select the event in the list to add one or more event handlers.

### Event descriptions

|Event|Description|
|-----|-----------|
|Color Selected|Dispatched when a new selection is made in any of the color picker views. Payload contains selected color string in HEX format, such as: \#278EFC00.|
|Save Clicked|Dispatched when Save button is clicked. Payload contains selected color string is in HEX format.|
|Cancel Clicked|Dispatched when Cancel button is clicked. Payload contains initial color string in HEX format.|
|Custom Color Added|Dispatched when a new custom color is added.|
|Custom Color Deleted|Dispatched when a custom color is deleted.|

