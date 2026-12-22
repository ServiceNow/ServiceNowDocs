---
title: Illustration component setup
description: Give users a way to create a custom set of illustrations in experiences by using the component.Define the attributes of the illustration used in the component with these properties.The component has no configurable actions \(events\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/illustration-component-uib-setup.html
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

# Illustration component setup

Give users a way to create a custom set of illustrations in experiences by using the  component.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.illustration-content-tree"\] Alt text: Image showing Illustration content tree

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the Illustration label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Illustration component properties

Define the attributes of the illustration used in the  component with these properties.

|Field|Property|Description|
|-----|--------|-----------|
|Illustration|illustration|Name of the illustration to use. Select an image from the dropdown that fits the use case, such as an error or a completed task.|
|Size|size|Size of the illustration asset to use. If you select **auto**, the component chooses the appropriate illustration based on the current size of the now-illustration component.|
|Alt text|alt|Alternative text to use on the `<img>` tag of the illustration. By default, there isn't any alternative text.|

## Illustration component events

The  component has no configurable actions \(events\).

