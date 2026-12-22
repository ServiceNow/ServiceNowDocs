---
title: Active call component setup
description: Manages active phone calls, including actions like disconnect, mute, hold, record, and transfer. Part of the Interaction Controls Component plugin \(com.app\_interaction\_control\).Properties in the Active call component have preset configuration values. You can accept these values or override them manually.If you have chosen a preset containing events, data handlers for those events are pre-selected by the controller, and no manual configuration is required. If the component has events that aren't included in the preset, you must add data handlers manually to configure those events.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/active-call-component-uib-setup.html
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

# Active call component setup

Manages active phone calls, including actions like disconnect, mute, hold, record, and transfer. Part of the Interaction Controls Component plugin \(com.app\_interaction\_control\).

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for Active call that differentiates it from other components in the content tree.

    A descriptive label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

2.  Select the Active call component using one of these methods:

    -   Click anywhere within the component.
    -   Select the Action bar label you created for your component in the content tree.
    The preset selection panel appears in the pane on the right.

3.  Either select **None** to configure the component properties manually, or select one of the available presets to use pre-configured properties and events for the component.

    When you select the first preset on a page, a configuration panel appears with instructions for configuring the required controller for that preset. For more information, see 

4.  Supply the data that connects a preset to its controller and select **Use**.

    UI Builder automatically configures any other presets in the page to use the same controller with the same configuration. For more information, see .


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Active call component properties

Properties in the Active call component have preset configuration values. You can accept these values or override them manually.

### Available presets

-   **__Active call interaction control__**

    This preset is responsible for filtering the active call context and transfer call context based on the current active record. This preset requires the **Interaction control context** controller.


### Properties

|Label \[property\]|Description|
|------------------|-----------|
|Table|Table name associated with the Active call component.|
|Sys Id|SysId of the record in the table on which the Active call component renders.|
|Dev Mode|When set, uses the predefined default configuration for the Active call component.|

### Manual configuration

To configure properties manually, enter either static or dynamic input. Enter dynamic input by selecting the input type.

-   **Data binding**: Enables you to create dynamic property values derived from multiple sources, such as state variables \(@state\) in the page, URL variables \(@context\), or payloads from a data resource \(@data\). For details, see .
-   **Scripting**: Creates a scripted property value. For details on scripted values, see .

## Active call component events

If you have chosen a preset containing events, data handlers for those events are pre-selected by the controller, and no manual configuration is required. If the component has events that aren't included in the preset, you must add data handlers manually to configure those events.

The Events tab shows the events used by the Active call component. Events with presets are marked with the **Preset** badge. To show events that do not have preset configurations, select **+ Add event mapping**. If the component has only one event and that event does not have a preset, the event is displayed and is ready for configuration.

### Event handlers

Event handlers work with data resources to link the Active call actions to the data you want to display to your users. Select the event in the list to add one or more event handlers.

### Preset events

-   **__Active call interaction control__**

    This preset does not have any events.


### Event descriptions

|Event|Description|
|-----|-----------|
|OPENFRAME\_CUSTOM\_EVENT|This event is dispatched when the user clicks any of the call control actions on the Active call component. It sends in the relevant data corresponding to the clicked action.|

