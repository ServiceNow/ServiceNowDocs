---
title: Domain filter component setup
description: The component enables users to select table and indicator visualizations only for a specific domain to which they have access.Assign a name to your . The other properties are read-only.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/domain-filter-component-uib-setup.html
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

# Domain filter component setup

The  component enables users to select table and indicator visualizations only for a specific domain to which they have access.

## Before you begin

**Important:** The  component requires the Performance Analytics Domain Support \(com.snc.pa.domain\_support\) plugin. Domain configuration also must be created. For more information, see [Create a domain configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/create-domain-configuration.md)

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.domain-filter-content-tree"\] Alt text: Content tree showing domain filter component

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Domain filter component properties

Assign a name to your . The other properties are read-only.

<table id="table_iqv_cw3_g4b"><thead><tr><th>

Field

</th><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Filter name

</td><td>

filterName

</td><td>

Meaningful, descriptive name of the domain filter

</td></tr><tr><td>

Domain display

</td><td>

domainDisplay

</td><td>

Filter on either a Performance Analytics domain configuration or a standard domain list.Values: grouped \(Performance Analytics domain configuration\), list \(standard list\)

 Default: grouped

</td></tr><tr><td>

Include global domain data

</td><td>

includeGlobalDomain

</td><td>

When true, includes values from records in the global domain. The global domain usually includes only configuration records.Default: true

</td></tr></tbody>
</table>## Domain filter component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the  component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  actions to the data you want to display to your users. Select the event in the list to add one or more event handlers.

### Event descriptions

|Event|Description|
|-----|-----------|
|Domain filter applied|Dispatches the sys\_id of the domain when the filter is applied.|

