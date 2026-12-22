---
title: Catalog Item component setup
description: A component is an option enabling users to order goods and request services for themselves or for others.Configure the component with these properties.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/catalog-item-component-uib-setup.html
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

# Catalog Item component setup

A  component is an option enabling users to order goods and request services for themselves or for others.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  component that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.catalog-item-content-tree"\] Alt text: content tree

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Catalog Item component properties

Configure the  component with these properties.

<table id="table_vvg_m5d_h4b"><thead><tr><th>

Field

</th><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Sys Id

</td><td>

sysId

</td><td>

Sys ID of the catalog item.

</td></tr><tr><td>

Requested For ID

</td><td>

requestedForId

</td><td>

Sys ID of the user that the catalog item is requested for.

</td></tr><tr><td>

Request For Header

</td><td>

showRequestForHeader

</td><td>

Option to change the position of the Requested For type variable.-   If set to true, the Requested For type variable is displayed at the header.
-   If set to false, the Requested For type variable is displayed along with other variables in the variable editor.

</td></tr><tr><td>

Submit Position

</td><td>

submitPosition

</td><td>

Aligns the request button in the container.

</td></tr></tbody>
</table>## Catalog Item component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the  component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  actions to the data you want to display to your users. Select the event in the list to add one or more event handlers.

### Event descriptions

|Event|Description|
|-----|-----------|
|Request Generated|Dispatched when a request is generated.|

