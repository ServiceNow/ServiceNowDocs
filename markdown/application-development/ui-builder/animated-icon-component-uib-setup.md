---
title: Animated icon component setup
description: The component is a numeric indicator that displays a count of unread messages, notifications, and so on.Configure the size and ARIA properties for your component.The component has no events.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/animated-icon-component-uib-setup.html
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

# Animated icon component setup

The  component is a numeric indicator that displays a count of unread messages, notifications, and so on.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the .

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Animated icon component properties

Configure the size and ARIA properties for your  component.

<table id="table_tsr_g5y_znb"><thead><tr><th>

Label \[property\]

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Icon\[icon\]

</td><td>

There is no need to set this property, as the default is **Ai-sparkle-fill**. There are no other animated icons available.

</td></tr><tr><td>

Size\[size\]

</td><td>

​Size of the animated icon.Default: **medium**

</td></tr><tr><td>

ARIA properties\[configAria\]

</td><td>

An object whose keys reference a specific HTML element within the dropdown. The value of each key is an object that contains an ARIA property and corresponding value. These ARIA properties are set on the specified element.

</td></tr></tbody>
</table>## Animated icon component events

The  component has no events.

