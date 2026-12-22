---
title: Viewport modal setup
description: The modal enables you to dynamically pass content into a modal through an event binding, using a client script.Using the modal template for reference, configure the properties that control the behavior and appearance of the modal.Select event handlers to configure the actions \(events\) provided with the modal.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/viewport-modal-uib-setup.html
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

# Viewport modal setup

The  modal enables you to dynamically pass content into a modal through an event binding, using a client script.

## Before you begin

Role required: admin

## Procedure

1.  In the UI Builder content pane, select the component from which the modal will open.

2.  Add the modal to the component.



3.  Select the  modal type from the panel that appears.

    \[Omitted image "image.select-viewport-modal"\] Alt text:

    The template for the  modal appears on the canvas.

    \[Omitted image "image.viewport-modal-template"\] Alt text: Shows the template that appears when configuring the viewport modal


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Viewport modal properties

Using the modal template for reference, configure the properties that control the behavior and appearance of the  modal.

<table id="table_nr5_gxl_pvb"><thead><tr><th>

Label \[property\]

</th><th>

Descriptio

</th></tr></thead><tbody><tr><td>

Modal size\[size\]

</td><td>

Size of the modal. The options are:-   Small
-   Medium \(default\)
-   Large
-   Fullscreen

</td></tr><tr><td>

Hide Padding\[bare\]

</td><td>

Show or hide pre-bundled styling for the modal.Default: **false**

</td></tr><tr><td>

Hide Close Button\[disableDismiss\]

</td><td>

When set to **true**, the dismiss icon in the modal is omitted, and pressing **Escape** doesn't close the modal.Default: **false**

</td></tr><tr><td>

Defer modal content loading\[defer\]

</td><td>

When set to false, connects the modal content when the page loads.Default: **true**

</td></tr><tr><td>

Aria labeledby\[labelledby\]

</td><td>

Selects the element to represent the modal's ARIA label.

</td></tr></tbody>
</table>## Viewport modal events

Select event handlers to configure the actions \(events\) provided with the  modal.

### Event descriptions

<table id="table_gob_wgr_4vb"><thead><tr><th>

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