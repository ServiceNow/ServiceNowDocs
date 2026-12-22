---
title: iframe modal setup
description: The modal displays content from existing iframe content fetched from a URL or from data.Using the modal template for reference, configure the properties that control the behavior and appearance of the modal.Select event handlers to configure the actions \(events\) provided with the modal.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/iframe-modal-uib-setup.html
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

# iframe modal setup

The  modal displays content from existing iframe content fetched from a URL or from data.

## Before you begin

Role required: admin

## Procedure

1.  In the UI Builder content pane, select the component from which the modal will open.

2.  Add the modal to the component.



3.  Select the  modal type from the panel that appears.

    \[Omitted image "image.select-iframe-modal"\] Alt text: Modal selection panel with the iframe modal selected

    The template for the  modal appears on the canvas.

    \[Omitted image "image.iframe-modal-template"\] Alt text: Shows the template that appears when configuring the iframe modal


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## iFrame modal properties

Using the modal template for reference, configure the properties that control the behavior and appearance of the  modal.

<table id="table_owz_f2b_4vb"><thead><tr><th>

Label \[property\]

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Header\[headerLabel\]

</td><td>

The modal title or label.

</td></tr><tr><td>

Source url\[src\]

</td><td>

URL to load into the iframe.

</td></tr><tr><td>

Data\[params\]

</td><td>

The params or initial data to embed in the iframe modal.

</td></tr><tr><td>

Modal size\[size\]

</td><td>

Size of the modal. The options are:-   Small
-   Medium \(default\)
-   Large
-   Fullscreen

</td></tr><tr><td>

Disable sandbox\[disableSandbox\]

</td><td>

Lifts the following restrictions with these settings:-   **false**: `allow-scripts`
-   **true**
    -   allow-forms
    -   allow-modals
    -   allow-popups
    -   allow-presentation
    -   allow-same-origin
    -   allow-scripts
    -   allow-downloads

 Default: **false**

</td></tr><tr><td>

Defer modal content loading\[defer\]

</td><td>

When set to false, connects the modal content when the page loads.Default: **true**

</td></tr></tbody>
</table>## iFrame modal events

Select event handlers to configure the actions \(events\) provided with the  modal.

### Event descriptions

<table id="table_gob_fgb_4vb"><thead><tr><th>

Event

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Canvas iframe Closed

</td><td>

Notifies the calling page that the iframe has finished rendering.

</td></tr><tr><td>

Modal closed

</td><td>

The user closes the modal.The payload contains `modalId`, the ID of the modal being closed.

</td></tr><tr><td>

Modal opened

</td><td>

The user opens the modal.The payload contains `modalId`, the ID of the modal being opened.

</td></tr></tbody>
</table>