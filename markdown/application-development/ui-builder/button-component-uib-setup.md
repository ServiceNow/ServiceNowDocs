---
title: Button component setup
description: The component is a selectable input containing a text label and an optional icon that enables users to trigger an action. The default configuration for a button is plain text within a container, which can have different styles based on the variant you choose.Configure the appearance and features of the component.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/button-component-uib-setup.html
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

# Button component setup

The  component is a selectable input containing a text label and an optional icon that enables users to trigger an action. The default configuration for a button is plain text within a container, which can have different styles based on the variant you choose.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your button that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.button-config-content-tree"\] Alt text: Component with label displayed in the content tree

2.  Select the button component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the button label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Button component properties

Configure the appearance and features of the  component.

<table id="table_lm2_fcs_xnb"><thead><tr><th>

Label \[property\]

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Label\[label\]

</td><td>

Inner label of the button.

</td></tr><tr><td>

Variant\[variant\]

</td><td>

Color and behavior of the button.

</td></tr><tr><td>

Size\[size\]

</td><td>

Size of the button.

</td></tr><tr><td>

Disabled\[disabled\]

</td><td>

Option to disable the component. When this property is set to true, the button color is muted and user interaction is unavailable.Default: **false**

</td></tr><tr><td>

Icon\[icon\]

</td><td>

Icon to display inside the button.

</td></tr><tr><td>

Animated icon\[animatedIcon\]

</td><td>

Animated icon to display inside the button.

</td></tr><tr><td>

Tooltip label\[tooltipContent\]

</td><td>

Text that is displayed when hovering either of the buttons.

</td></tr><tr><td>

ARIA properties\[configAria\]

</td><td>

An object whose keys reference a specific HTML element within the dropdown. The value of each key is an object that contains an ARIA property and corresponding value. These ARIA properties are set on the specified element.

</td></tr></tbody>
</table>## Button component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the  component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  actions to the data you want to display to your users. Select the event in the list to add one or more event handlers.

|Event|Description|
|-----|-----------|
|Button clicked|Dispatched when the user interacts with the button.|

