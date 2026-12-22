---
title: Custom modal setup
description: A modal displays a variety of information in a custom overlay window. For example, you can require the user to complete an action or provide information to return to the main application.Using the modal template for reference, configure the properties that control the behavior and appearance of the modal.Select event handlers to configure the actions \(events\) provided with the modal.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/custom-modal-uib-setup.html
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

# Custom modal setup

A modal displays a variety of information in a custom overlay window. For example, you can require the user to complete an action or provide information to return to the main application.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  In the UI Builder content pane, select the component from which the modal will open.

2.  Add the modal to the component.



3.  Select the  modal type from the panel that appears.

    \[Omitted image "image.select-custom-modal"\] Alt text: Modal selection panel with the custom modal selected

    The template for the  modal appears on the canvas.

    \[Omitted image "image.custom-modal-template"\] Alt text: Shows the template that appears when configuring the custom modal


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Custom modal properties

Using the modal template for reference, configure the properties that control the behavior and appearance of the  modal.

<table id="table_hkm_nrq_pvb"><thead><tr><th>

Label \[property\]

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Modal size\[size\]

</td><td>

Size of the modal. The options are:-   Small
-   Medium \(default\)
-   Large
-   Fullscreen

</td></tr><tr><td>

Hide Padding\[hidePadding\]

</td><td>

When set to true, removes the default padding inside the modal.Default: **false**

</td></tr><tr><td>

Hide Close Button\[disableClose\]

</td><td>

When set to **true**, no close button displays in the modal, and closing the modal via the keyboard is disabled. If you enable this property, you must replace the close functionality elsewhere within the modal. Some valid use cases for setting this property would be a Session Timeout dialog or a Terms &amp; Conditions type modal where an explicit action is required to proceed.

</td></tr><tr><td>

Defer modal content loading\[defer\]

</td><td>

When set to false, connects the modal content when the page loads.Default: **true**

</td></tr><tr><td>

Aria labelledby\[aria-labelledby\]

</td><td>

Aria element that represents the modal label.

</td></tr></tbody>
</table>## Custom modal events

Select event handlers to configure the actions \(events\) provided with the  modal.

### Event descriptions

<table id="table_jvp_jsq_pvb"><thead><tr><th>

Event

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Modal closed

</td><td>

The user closes the modal.The payload contains `modalId`, the ID of the modal being closed.

</td></tr><tr><td>

Modal opened

</td><td>

The user opens the modal.The payload contains `modalId`, the ID of the modal being opened.

</td></tr></tbody>
</table>