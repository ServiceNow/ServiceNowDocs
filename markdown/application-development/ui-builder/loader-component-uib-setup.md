---
title: Loader component setup
description: The components indicate a loading state with an animated spinner.Define the loader size, text, and labelled action button of your component with these properties.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/loader-component-uib-setup.html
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

# Loader component setup

The  components indicate a loading state with an animated spinner.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.loader-content-tree"\] Alt text: Image showing loader component content tree

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Loader component properties

Define the loader size, text, and labelled action button of your  component with these properties.

<table id="table_tm2_lqm_qnb"><thead><tr><th>

Field

</th><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Size

</td><td>

size

</td><td>

Size of the loader spinner

</td></tr><tr><td>

Label

</td><td>

label

</td><td>

Descriptive text of the loader**Note:** If the label is not specified, the property can be left empty and won't be displayed.

</td></tr><tr><td>

Action label

</td><td>

action

</td><td>

Labelled action button**Note:** If the action label is not specified, the property can be left empty and won't be displayed.

</td></tr></tbody>
</table>## Loader component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the  component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  actions to the data you want to display to your users. Select the event in the list to add one or more event handlers.

### Event descriptions

|Event|Description|
|-----|-----------|
|Button clicked|Button clicked by the user|

