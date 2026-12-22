---
title: Star Rating component setup
description: Give users a way to rate the content by using the component.Define the star size, rating display, number of stars, and the ARIA label of your component with these properties.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/star-rating-component-uib-setup.html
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

# Star Rating component setup

Give users a way to rate the content by using the  component.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see . For instructions on using the content tree, see [UI Builder tutorial](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-tutorial.md).\[Omitted image "image.star-rating-content-tree"\] Alt text: Image showing star rating content tree

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Star Rating component properties

Define the star size, rating display, number of stars, and the ARIA label of your  component with these properties.

<table id="table_y14_btp_rnb"><thead><tr><th>

Label \[property\]

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Read only\[readOnly\]

</td><td>

Display mode of the rating

</td></tr><tr><td>

Rating\[rating\]

</td><td>

Displayed rating

</td></tr><tr><td>

Size\[size\]

</td><td>

Size of the stars

</td></tr><tr><td>

Number of stars\[stars\]

</td><td>

Number of stars to be displayed

</td></tr><tr><td>

ARIA label\[ariaLabel\]

</td><td>

ARIA label for the rating

</td></tr></tbody>
</table>## Star Rating component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the  component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  actions to the data you want to display to your users. Select the event in the list to add one or more event handlers.

### Event descriptions

|Event|Description|
|-----|-----------|
|Star rating submitted|The star rating submitted by the user.|

