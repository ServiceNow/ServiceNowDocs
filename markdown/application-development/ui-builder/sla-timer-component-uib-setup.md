---
title: SLA timer component setup
description: The component counts down the time remaining on a task Service Level Agreement \(SLA\) and uses a highlighted value to indicate the status of the SLA.Identify the task and configuration records for which your is configured with these properties.The component doesn't have configurable events.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/sla-timer-component-uib-setup.html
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

# SLA timer component setup

The  component counts down the time remaining on a task Service Level Agreement \(SLA\) and uses a highlighted value to indicate the status of the SLA.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.sla-timer-content-tree"\] Alt text: Shows the label of the SLA timer that identifies the it in the content tree

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## SLA timer configuration properties

Identify the task and configuration records for which your  is configured with these properties.

<table id="table_jxh_5qc_ppb"><thead><tr><th>

Field

</th><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Task sys\_id

</td><td>

task

</td><td>

System identifier \(sys\_id\) of the task for which this SLA timer is displayed.

</td></tr><tr><td>

Configuration sys\_id

</td><td>

configuration

</td><td>

System identifier \(sys\_id\) of the configuration record specifying which SLA is shown.

</td></tr><tr><td>

Show Icon

</td><td>

show-icon

</td><td>

Controls whether the clock icon is shown in the timer. Default: **false**

</td></tr></tbody>
</table>## SLA timer component events

The  component doesn't have configurable events.

