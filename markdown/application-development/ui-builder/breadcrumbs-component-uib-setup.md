---
title: Breadcrumbs component setup
description: provide a browser path to navigate a hierarchy of linked pages with related content. The component provides a digital trail from the user's starting point to the current content, with the ability to navigate to each link.​Configure the display characteristics and overflow behavior of your component.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/breadcrumbs-component-uib-setup.html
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

# Breadcrumbs component setup

 provide a browser path to navigate a hierarchy of linked pages with related content. The component provides a digital trail from the user's starting point to the current content, with the ability to navigate to each link.​

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  component that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.breadcrumbs-content-tree"\] Alt text: Content tree showing custom named breadcrumbs component

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Breadcrumbs component properties

Configure the display characteristics and overflow behavior of your  component.

<table id="table_txn_1dh_ynb"><thead><tr><th>

Field

</th><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Items

</td><td>

items

</td><td>

List of breadcrumbs to display, in sorted order, from the first page to the current page.Default: `[{\"label\":\"First Item\",\"href\":\"#\",\"icon\":\"home-outline\",\"hideLabel\":true},{\"label\":\"Breadcrumbs1\",\"href\":\"#\"},{\"label\":\"Breadcrumbs2\",\"href\":\"#\"},{\"label\":\"Breadcrumbs3\"}]`

</td></tr><tr><td>

Delimiter

</td><td>

delimiter

</td><td>

Defines the symbol to use as a separator between breadcrumb items.Choices: **Chevron** or **Arrow**

 Default: **Chevron**

</td></tr><tr><td>

Overflow

</td><td>

overflow

</td><td>

Defines the overflow behavior.Choices:

-   **Collapse**: Collapses items into a dropdown when the breadcrumb is too large for its container and cannot remain on one line.
-   **Truncate-collapse**: First truncates text down to a minimum size, then collapses it into a dropdown.
-   **Wrap**: Causes the breadcrumb to wrap to multiple lines.

 Default: **Collapse**

</td></tr><tr><td>

Overflow menu position

</td><td>

overflowMenuPosition

</td><td>

Defines the position at which to display the overflow menu. When the breadcrumb overflow property is set to **collapse** or **truncate-collapse**, users can set the overflow position.Choices:

-   **Start**: Subpage links adjacent to the home page collapse into the overflow menu.
-   **End**: Subpage links adjacent to the current page collapse into the overflow menu.

Default: **Start**

</td></tr></tbody>
</table>## Breadcrumbs component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the  component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  actions to the data you want to display to your users. Select the event in the list to add one or more event handlers.

### Event descriptions

|Event|Description|
|-----|-----------|
|Breadcrumbs item clicked|Action dispatched when a breadcrumb is selected. Contains the item from the `items` array that the user selected.|

