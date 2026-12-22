---
title: Card Base Actions component setup
description: The subcomponent displays one to three large action buttons on a card. Add as a subcomponent of a .Configure the properties.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/card-actions-component-uib-setup.html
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

# Card Base Actions component setup

The  subcomponent displays one to three large action buttons on a card. Add as a subcomponent of a .

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  component that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.card-actions-content-tree"\] Alt text: in content tree, as a subcomponent of a in a Repeater.

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Card Base Actions component properties

Configure the  properties.

<table id="table_cz2_mnc_2sb"><thead><tr><th>

Label\[property\]

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Items\[items\]

</td><td>

An array of objects that define the buttons in the component. Configure up to three objects, one for each button. The keys for each object are properties for the Button component. For more information about these properties, see [Button](https://developer.servicenow.com/dev.do#!/reference/now-experience/sandiego/now-components/now-button/overview).-   `label: string` \(Required\) Label describing the action.
-   `icon: string` Icon displayed with the label.
-   `variant: string` Button style variant.
-   `disabled: boolean` Set to **true** to mute the button color and disable user click interactions.
-   `clickActionType: string = "NOW_CARD_ACTIONS#ACTION_CLICKED"` Configure to override the default action type dispatched when the user clicks the action.
-   `tooltipContent: string` Text to display in the optional tooltip associated with the button.

</td></tr></tbody>
</table>## Card Base Actions component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the  component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  actions to the data you want to display to your users. Select the event in the list to add one or more event handlers.

<table id="table_gmb_5bd_2sb"><thead><tr><th>

Event

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Card actions action clicked

</td><td>

Dispatched when the user clicks a button. The payload includes a reference to the clicked item and action. To override the action type, configure `item.clickActionType`.Payload type: `{action: Object}`

</td></tr></tbody>
</table>