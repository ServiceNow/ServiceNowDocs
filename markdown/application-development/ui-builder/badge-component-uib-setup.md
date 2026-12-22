---
title: Badge component setup
description: The component is a numeric indicator that displays a count of unread messages, notifications, and so on.Configure the display of your component with these properties.The component has no configurable events.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/badge-component-uib-setup.html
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

# Badge component setup

The  component is a numeric indicator that displays a count of unread messages, notifications, and so on.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the .

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.badge-content-tree"\] Alt text: Badge component with label displayed in the content tree.

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Badge component properties

Configure the display of your  component with these properties.

|Field|Property|Description|
|-----|--------|-----------|
|Style|variant|Style of the badge.|
|Color|status|Background color of the badge.|
|Size|size|Size of the badge.|
|Value|value|Number displayed in the badge.|
|Round large numbers|round|Option to round up when the badge displays large numbers. Uses the abbreviations **K**, **M**, **B**, and **T** to represent large numbers. For example, instead of **1000**, the system displays **1K**. Instead of **5376000**, the system displays **5.4M**.|

## Badge component events

The  component has no configurable events.

