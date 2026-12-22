---
title: Content tree component setup
description: The Content tree component combines and organizes data into an expandable and selectable tree structure. You can configure the tree structure to include options such as identifiers, highlighted values, chevrons, text, icons, and dividers.Configure the appearance and features of the component.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/content-tree-component-uib-setup.html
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

# Content tree component setup

The Content tree component combines and organizes data into an expandable and selectable tree structure. You can configure the tree structure to include options such as identifiers, highlighted values, chevrons, text, icons, and dividers.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your Content tree that differentiates it from other components in the .

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.content-tree-content-tree"\] Alt text: Component with label displayed in the content tree

2.  Select the Content tree component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the Content tree label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Content tree component properties

Configure the appearance and features of the  component.

|Field|Property|Description|
|-----|--------|-----------|
| |
| |
| |
| |
| |
| |
| |
| |
| |
| |
| |
| |
| |
| |

## Content tree component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the  component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  actions to the data you want to display to your users. Select the event in the list to add one or more event handlers.

### Event descriptions

|Event|Description|
|-----|-----------|
|Content tree item selected|Dispatched when the user selects an item on the content tree.|
|Content tree actionable item clicked|Dispatched when the user clicks an actionable tree item label.|
|Content tree action clicked|Dispatched when a user clicks a tree item action icon.|
|Content tree action mouseleave|Dispatched when a user's mouse stops hovering over a tree item action icon.|
|Content tree action mouseenter|Dispatched when a user's mouse hovers over a tree item action icon.|
|Content tree loading requested|Dispatched when a user triggers loading of a parent item's children from the server.|
|Content tree loading cancelled|Dispatched when a user cancels loading of a parent item's children from the server. Remove the item's path from the Loading items list even if it is currently in the error state. If the request can't be cancelled \(such as it used fetch\) and it succeeds later, then handle its response and add the children without re-expanding the item. If the request can't be cancelled and it fails later, then don't re-add the item to Loading items with an error message.|
|Content tree items set|Dispatched when the Items property should be updated.|
|Content tree expanded items set|Dispatched when the Expanded items property should be updated.|
|Content tree selected items set|Dispatched when the Selected items property should be updated.|

