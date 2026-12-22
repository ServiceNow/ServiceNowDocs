---
title: Agent assist component setup
description: enables agents to receive automatic search results that show possible solutions for records they open.Properties in the component have preset configuration values. You can accept these values or override them manually.If you have chosen a preset containing events, data handlers for those events are pre-selected by the controller, and no manual configuration is required. If the component has events that aren't included in the preset, you must add data handlers manually to configure those events.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/agent-assist-component-uib-setup.html
release: brazil
product: UI Builder
classification: ui-builder
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [UIB Setup Information, UI Builder, Builder library, Developing your application, Classic app development, Building applications]
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
---

# Agent assist component setup

 enables agents to receive automatic search results that show possible solutions for records they open.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for  that differentiates it from other components in the content tree.

    A descriptive label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.agent-assist-content-tree"\] Alt text: Shows the component in the UI Builder content tree

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The preset selection panel appears in the pane on the right.

    \[Omitted image "image.agent-assist-presets"\] Alt text: Shows the list of available presets for the component and the option for selecting manual configuration

3.  Select either **None** to configure the component properties manually, or select one of the available presets to use pre-configured properties and events for the component.

    When you select the first preset on a page, a configuration panel appears with instructions for configuring the required controller for that preset. For more information, see 

    \[Omitted image "image.agent-assist-preset-config"\] Alt text: Shows the preset configuration panel and the properties required to connect this preset to its required controller

4.  Supply the data that connects a preset to its controller and select **Use**.

    UI Builder automatically configures any other presets in the page to use the same controller with the same configuration. For more information, see .


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Agent assist component properties

Properties in the  component have preset configuration values. You can accept these values or override them manually.

### Available presets

-   **__Record agent assist__**

    This preset assists users in fulfilling a request by displaying related articles, incidents or cases, and recommending possible resolutions. This preset requires the **Record** controller.

    Properties included in this preset are:

    -   Table config
    -   Table
    -   Sys ID
    -   Form fields
    -   New record

### Properties

<table id="table_tkh_l2w_rnb"><thead><tr><th>

Label \[property\]

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Table config\[cxsTableConfig\]

</td><td>

Contextual search table configuration.

</td></tr><tr><td>

Table\[table\]

</td><td>

Table name of the record on which agent assist appears.

</td></tr><tr><td>

Sys ID\[sysId\]

</td><td>

Sys ID of the record on which agent assist appears.

</td></tr><tr><td>

Form fields\[fields\]

</td><td>

Form fields to include from the record on which agent assist appears.

</td></tr><tr><td>

New record\[isNewRecord\]

</td><td>

Option to define if the record is a new record.Default: **false**

</td></tr></tbody>
</table>### Manual configuration

To configure properties manually, enter either static or dynamic input. Enter dynamic input by selecting the input type.

-   **Data binding**: Enables you to create dynamic property values derived from multiple sources, such as state variables \(@state\) in the page, URL variables \(@context\), or payloads from a data resource \(@data\). For details, see .
-   **Scripting**: Creates a scripted property value. For details on scripted values, see .

## Agent assist component events

If you have chosen a preset containing events, data handlers for those events are pre-selected by the controller, and no manual configuration is required. If the component has events that aren't included in the preset, you must add data handlers manually to configure those events.

The Events tab shows the events used by the  component. Events with presets are marked with the **Preset** badge. To show all events, select **+ Add event mapping**.

\[Omitted image "image.agent-assist-events"\] Alt text: Shows the list of agent assist events included with the preset, marked with the preset badge

### Event handlers

Event handlers work with data resources to link the  actions to the data you want to display to your users. Select the event in the list to add one or more event handlers. For information about event handlers, see .

\[Omitted image "image.agent-assist-events-add-handler"\] Alt text: Shows a preset event for with an event handler that adds alert notification to the action

### Preset events

-   **__Record agent assist__**

    This preset provides data handlers for these events:

    -   Save record
    -   Trigger form UI Action
    -   Set record value

### Event descriptions

|Event|Description|
|-----|-----------|
|Open record|Action to open a record in a Workspace sub tab.|
|Add notifications|Array of notification objects.|
|Save record|Action to save the current record.|
|Trigger form UI action|Action that triggers a form UI action.|
|Set record value|Action that sets a record value.|

