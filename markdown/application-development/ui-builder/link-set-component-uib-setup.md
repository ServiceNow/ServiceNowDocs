---
title: Link Set component setup
description: The component provides web links to users so they can navigate to relevant resources.Configure the labels, links, and dimensions of your The component has no configurable actions \(events\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/link-set-component-uib-setup.html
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

# Link Set component setup

The  component provides web links to users so they can navigate to relevant resources.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.link-set-config-content-tree"\] Alt text: Component with label displayed in the content tree

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Link Set component properties

Configure the labels, links, and dimensions of your 

<table id="table_yxb_3xn_mnb"><thead><tr><th>

Field

</th><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Heading

</td><td>

heading

</td><td>

Text to introduce the link set. You configure this text by updating the JSON. For more information on the JSON properties, see [Link Set API](https://developer.servicenow.com/dev.do#!/reference/now-experience/sandiego/shared-components/now-link-set/api).

</td></tr><tr><td>

Links

</td><td>

links

</td><td>

Links to display in the link set. You configure the links by updating the JSON. For more information on the JSON properties, see [Link Set API](https://developer.servicenow.com/dev.do#!/reference/now-experience/sandiego/shared-components/now-link-set/api).

</td></tr><tr><td>

Indent links

</td><td>

indentLinks

</td><td>

Option to indent the links.

</td></tr><tr><td>

Browse link

</td><td>

browseLink

</td><td>

Link to send users to when they click **Browse all**. You configure this link by updating the JSON. For more information on the JSON properties, see [Link Set API](https://developer.servicenow.com/dev.do#!/reference/now-experience/sandiego/shared-components/now-link-set/api).

</td></tr><tr><td>

Minimum width

</td><td>

minWidth

</td><td>

Minimum width, in pixels, of the link set component. If a user condenses the page in their system browser, the component can't condense any smaller than this width. By default, the minimum width is 150 pixels.

</td></tr><tr><td>

Width

</td><td>

width

</td><td>

Default width, in pixels, of the link set component on the page. By default, the width is 300 pixels.

</td></tr><tr><td>

Size

</td><td>

size

</td><td>

Size of the link set component. You can select **Medium** or **Large**.

</td></tr><tr><td>

Variant

</td><td>

variant

</td><td>

Color scheme to apply to the text of the link set.

</td></tr></tbody>
</table>## Link Set component events

The  component has no configurable actions \(events\).

