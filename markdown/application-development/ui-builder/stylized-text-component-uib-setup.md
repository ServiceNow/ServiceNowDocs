---
title: Stylized text component setup
description: The component enables designers to stylize text in their experiences using CSS.Properties in the component have optional preset configuration values. You can accept these values or override them manually.The component doesn't have configurable events.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/stylized-text-component-uib-setup.html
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

# Stylized text component setup

The  component enables designers to stylize text in their experiences using CSS.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for  that differentiates it from other components in the content tree.

    A descriptive label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.stylized-text-content-tree"\] Alt text: Shows the label for the stylized text component in the content tree

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component on the page.
    -   Select the label you created for your component in the content tree.
    The preset selection panel appears in the pane on the right.

    \[Omitted image "image.stylized-text-presets"\] Alt text: Shows the selection panel with the preset for the stylized text component

3.  Select either **None** to configure the component properties manually, or select one of the available presets to use pre-configured properties and events for the component.

    When you select the first preset on a page, a configuration panel appears with instructions for configuring the required controller for that preset. For more information, see 

    \[Omitted image "image.stylized-text-preset-config"\] Alt text: Shows the configuration panel for connecting the preset to the required controller

4.  Supply the data that connects a preset to its controller and select **Use**.

    UI Builder automatically configures any other presets in the page to use the same controller with the same configuration. For more information, see 


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Stylized text component properties

Properties in the  component have optional preset configuration values. You can accept these values or override them manually.

### Available presets

-   **Record subheading**

    This preset provides text with a predefined appearance and size for use as a subheading in a record heading. This preset requires the **Record** controller.

    Properties included in this preset are:

    -   Text
    -   HTML tag
    -   CSS

### Properties

<table id="table_c2r_nnc_bow"><thead><tr><th>

Label \[property\]

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Text\[text\]

</td><td>

Text to display. The default is: "Let's workflow it.

</td></tr><tr><td>

HTML tag \[tag\]

</td><td>

HTML element that wraps the text. The choices are: -   div
-   h1 - h5
-   p \(default with the preset\)
-   pre
-   span

</td></tr><tr><td>

CSS \[css\]

</td><td>

CSS directly inserted above the text in a &lt;style&gt; tag.Default text characteristics: `* { overflow: hidden; white-space: nowrap; text-overflow: ellipsis; margin: 0px; font-size: 1rem; color: RGB(var(--now-color_text--secondary,var(--now-color--neutral-12,66,80,81)));}`

</td></tr></tbody>
</table>### Manual configuration

To configure the properties manually, enter either static or dynamic input. Enter dynamic input by selecting the input type.

-   **Data binding**: Enables you to create dynamic property values derived from multiple sources, such as state variables \(@state\) in the page, URL variables \(@context\), or payloads from a data resource \(@data\). For details, see .
-   **Scripting**: Creates a scripted property value. For details on scripted values, see .

## Stylized text component events

The  component doesn't have configurable events.

