---
title: Configure widgets
description: Configure the widgets in the Manager Hub and Team Insights pages in Your team menu in Employee Center as per your business requirements.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/hr-service-delivery/configure-team-insights.html
release: brazil
product: HR Service Delivery
classification: hr-service-delivery
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Configure Manager Hub, Manager Hub, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Configure widgets

Configure the widgets in the Manager Hub and Team Insights pages in Your team menu in Employee Center as per your business requirements.

## Before you begin

Role required: sn\_mh.admin, sp\_admin

## Procedure

1.  Navigate to **All** &gt; **Employee Center**.

    The Employee Center portal opens.

2.  Navigate to **Manager Hub** &gt; **Team Insights**.

3.  **CTRL+Right-click** on any widget and select **Page in Designer**.

    The Service Portal Designer page opens.

    1.  In the Manager Hub prompts widget, click the **Edit** icon:
        -   In **Title**, provide a suitable title to the widget.
        -   In **Suggestion Categories**, specify the categories on which you want to apply the settings.
        -   In **Presentation**, **Suggestion per row**, specify the number of prompts that you want to display in a row in the widget.
        -   Click **Save**.
    2.  In the About the team or Employee Journeys, click the **Edit** icon:
        -   In **Section Title**, provide a suitable title to the widget.
        -   In **Reports**, select the reports that you want to display in the widget. Specify the order in which you want the reports to appear in the widget.
        -   In **PA widgets**, select the PA reports that you want to display in the widget.

            **Note:** For advanced chart configurations, use sysIDs from the Report and PA widgets tables.

        -   In **Suggestion Categories**, specify the categories on which you want to apply the settings.
        -   In **Chart Layout**, specify the number of charts in a row. The default value is two charts per row.
        -   In **Chart height**, indicate the height of the chart.
        -   In **Advanced**, add a script to customize and display content in the widget.
        -   Click **Save**.

**Parent Topic:**[Configure Manager Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/hr-service-delivery/set-up-managerhub.md)

**Related topics**  


[RCA approvals for Manager Hub]()

[Activate a scheduled job]()

[Configure important dates]()

[Configure team requests]()

[Configure team data]()

[Configure team column data]()

[Configure team filters]()

[Set up View as Direct Reports]()

[Configure daily stats]()

[Configure to do mappings]()

