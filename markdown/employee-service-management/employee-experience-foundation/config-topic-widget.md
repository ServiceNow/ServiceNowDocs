---
title: Modify the topic header widget display
description: The topic header widget displays the topic and its child topics, including all the connected content associated with the topics. You can configure the instance options to control the appearance of the topic header widget, such as the topic description and the topic banner and icon.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/employee-experience-foundation/config-topic-widget.html
release: brazil
product: Employee Experience Foundation
classification: employee-experience-foundation
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Employee Center browse experience widgets, Setup Employee Center browse experience features, Configuring Employee Center, Employee Center, Employee Center \(Pro\), Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Modify the topic header widget display

The topic header widget displays the topic and its child topics, including all the connected content associated with the topics. You can configure the instance options to control the appearance of the topic header widget, such as the topic description and the topic banner and icon.

## Before you begin

Role required: sp\_admin or admin

## About this task

You can configure the topic header widget display using the following steps. To edit the banner image, page header, or description, see [Create and associate topics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/employee-experience-foundation/create-topics-for-taxonomy.md).

## Procedure

1.  Navigate to **All** &gt; **Self-Service** &gt; **Employee Center**.

    The Employee Center home page is displayed.

2.  Click a topic on the primary navigation bar.

    The topic page is displayed.

3.  Press and hold the control key, right-click the topic widget, and then select **Instance Options**.

    \[Omitted image "hr\_topic\_ins\_opt.png"\] Alt text: Topic widget instance options. The HR topic is shown as an example.

4.  Configure the instance options.

<table id="table_cq4_vdk_crb"><thead><tr><th>

Instance option

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Include Description

</td><td>

Description of the topic. Select this check box to show the description for the topic. This check box is selected by default.

</td></tr><tr><td>

Primary Display

</td><td>

This setting applies to all the topics. The choices are:-   **Text Only**: Select to display only the topic name.
-   **Icon**: Select to display an icon beside the topic name.
-   **Banner**: Select to display a banner in the background with the topic name.
Default value: Icon

</td></tr><tr><td>

Secondary Display

</td><td>

Provides the flexibility to apply this setting only to a select few topics. This setting overrides the primary display setting. The choices are:-   **Text Only**: Select to display only the topic name.
-   **Icon**: Select to display an icon beside the topic name.
-   **Banner**: Select to display a banner in the background with the topic name.
Default value: Banner

</td></tr><tr><td>

Select list of topics

</td><td>

Search for and select the topics to which you want to apply the secondary display setting.

</td></tr><tr><td>

Banner Background Color

</td><td>

Background color for the banner. The choices are:-   **Brand Primary**
-   **Brand Primary Darker**
-   **Brand Primary Lightest**
-   **Custom, Enter a hex code**
Default value: Brand Primary

</td></tr><tr><td>

Banner Background Color Hexcode

</td><td>

Specify a hex code for the banner background color. Enter a value in this field only if you select **Custom, Enter a hex code** in the **Banner Background Color** field.

</td></tr><tr><td>

Banner Image Position

</td><td>

How you want to position the banner in the widget. The choices are: -   **Left Top**
-   **Left Center**
-   **Left Bottom**
-   **Center Top**
-   **Center Center**
-   **Center Bottom**
-   **Right Top**
-   **Right Center**
-   **Right Bottom**
Default value: Center Center

</td></tr><tr><td>

Banner Image Display

</td><td>

The choices are:-   **Scale to fit**: Scales the image to fit the entire widget.
-   **Original size**: Displays the original image in the widget.
Default value: Scale to fit

</td></tr><tr><td>

Banner Text Overlay Color

</td><td>

Overlay color for the banner text. The choices are:-   **Overlay Dark**
-   **Overlay Light**
Default value: Overlay Dark

</td></tr><tr><td>

Banner Text Overlay Opacity

</td><td>

Opacity of the banner text overlay. The choices are:-   **0**
-   **0.1**
-   **0.2**
-   **0.3**
-   **0.4**
-   **0.5**
-   **0.6**
-   **0.7**
-   **0.8**
-   **0.9**
-   **1**
Select **0** for full transparency and **1** for no transparency.

Default value: 0.5

</td></tr><tr><td>

Icon Background Color

</td><td>

Background color for the icon. The choices are:-   **Background Primary**
-   **Background Secondary**
-   **Background Tertiary**
-   **Custom, Enter a hex code**
Default value: Background Primary

</td></tr><tr><td>

Icon Background Color Hexcode

</td><td>

Specify a hex code for the icon background color. Enter a value in this field only if you select **Custom, Enter a hex code** in the **Icon Background Color** field.

</td></tr></tbody>
</table>5.  Click **Save**.


**Parent Topic:**[Employee Center browse experience widgets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/employee-experience-foundation/custom-widget-landing-ec.md)

