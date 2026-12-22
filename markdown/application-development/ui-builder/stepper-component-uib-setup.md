---
title: Stepper component setup
description: The is a tabular navigation that enables users to progress through a process, view their current location, and move to other steps.Configure the items that appear in the with these properties.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/stepper-component-uib-setup.html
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

# Stepper component setup

The  is a tabular navigation that enables users to progress through a process, view their current location, and move to other steps.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the .

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.stepper-content-tree"\] Alt text: Stepper component with label displayed in the content tree.

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Stepper component properties

Configure the items that appear in the  with these properties.

<table id="table_xnm_jrl_znb"><thead><tr><th>

Label \[property\]

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Items\[items\]

</td><td>

Array of objects describing the steps in the stepper.```
{
  "label": {
    "type": "string",
    "translatable": true
  },
  "id": {
    "type": [
      "string",
      "number"
    ]
  },
  "icon": {
    "type": "string"
  },
  "sublabel": {
    "type": "string",
    "translatable": true
  },
  "progress": {
    "type": "string",
    "enum": [
      "none",
      "partial",
      "done"
    ]
  },
  "disabled": {
    "type": "boolean"
  }
}
```

</td></tr><tr><td>

Selected item\[selectedItem\]

</td><td>

ID of the current step.

</td></tr><tr><td>

Manage selected item\[manageSelectedItem\]

</td><td>

Overrides automatic updates to the selected item property. Use the **Selected item set** event to intercept the requested change and handle it manually.

</td></tr><tr><td>

Hide numbers\[hideNumbers\]

</td><td>

Hides the numbers on each step in the stepper.

</td></tr><tr><td>

Show completed count\[showCompletedCount\]

</td><td>

Displays a count under the stepper that shows the number of completed steps and the number of total steps.

</td></tr><tr><td>

Read only\[readonly\]

</td><td>

Renders stepper in a presentation mode, removing all interactivity except for pagination.

</td></tr><tr><td>

Page to selected item\[pageToSelectedItem\]

</td><td>

Navigates to the page assigned to **selectedItem**.

</td></tr><tr><td>

Size\[size\]

</td><td>

Sets the stepper size. Options are **small** or **medium**.

</td></tr><tr><td>

Label position\[labelPosition\]

</td><td>

Position of the stepper label. Options are **top**, **bottom**, or **right**.

</td></tr></tbody>
</table>## Stepper component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the  component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  actions to the data you want to display to your users. Select the event in the list to add one or more event handlers.

### Event descriptions

|Event|Description|
|-----|-----------|
|Stepper selected item set|Dispatched when a step is selected.|
|Stepper next page button clicked|Dispatched when the stepper is paginated and the user clicks the "next page" button to see additional steps that are not visible in the current view.|
|Stepper previous page button clicked|Dispatched when the stepper is paginated and the user clicks the "previous page" button to see previous steps that are not visible in the current view.|

