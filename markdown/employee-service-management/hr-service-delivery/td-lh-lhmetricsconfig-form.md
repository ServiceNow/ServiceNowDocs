---
title: Leader Hub Metric Configurations table
description: The form associated with a record in the Leader Hub Metric Configurations table enables you to configure metrics for employee engagement with certain applications in the Talent Development suite. The configurable options are applicable to the metrics that appear in the Growth engagement widget and the employee cards that appear on the Org talent page.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/hr-service-delivery/td-lh-lhmetricsconfig-form.html
release: brazil
product: HR Service Delivery
classification: hr-service-delivery
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Reference, Leader Hub, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Leader Hub Metric Configurations table

The form associated with a record in the Leader Hub Metric Configurations table enables you to configure metrics for employee engagement with certain applications in the Talent Development suite. The configurable options are applicable to the metrics that appear in the Growth engagement widget and the employee cards that appear on the Org talent page.

The form that appears when you create a record in the Leader Hub Metric Configurations table contains the following fields:

<table id="table_unm_33h_2cc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

**Name**

</td><td>

The name of the application for which you're creating metrics. This field value should match the value you select in the **Metric** field.

</td></tr><tr><td>

**Analytics URL**

</td><td>

The URL for the user interface builder \(UIB\) page that contains the graphs for the application you select in the **Metric** field.

</td></tr><tr><td>

**Metric Calculation Base**

</td><td>

The base for the metric calculation for the application you select in the **Metric** field. Options are as follows:-   Select **Employee Count** to have metrics calculated based on the number of employees using the application you specify in the **Metric** field.
-   Select **Managers Count** to have metrics calculated based on the number of managers using the application you specify in the **Metric** field.
-   Select **ICs Count** to have metrics calculated based on the number of individual contributors using the application you specify in the **Metric** field.

</td></tr><tr><td>

**Tooltip**

</td><td>

Alternate text to provide further details about the employee engagement metric you're configuring.

</td></tr><tr><td>

**Icon**

</td><td>

Image for the employee engagement metric that you create. This image is associated with the application that you select in the **Metric** field.

</td></tr><tr><td>

**Application**

</td><td>

Field value is set to **Leader Hub** by default.

</td></tr><tr><td>

**Domain**

</td><td>

The domain in which your metric configuration data is available.

</td></tr><tr><td>

**Description**

</td><td>

A description to describe the metric you're configuring for the application you selected in the **Metric** field.

</td></tr><tr><td>

**Active**

</td><td>

Option to indicate whether the employee engagement metric is available to leaders when they access Leader Hub.

</td></tr><tr><td>

**Enable on Talent Visibility**

</td><td>

Option to indicate whether the employee engagement metric is visible on the Org talent page when you view a card that contains information about an employee.Administrators can select this option for up to three employee engagement metrics that they configure. The system generates the following error message when you exceed the maximum number of metrics permitted to have this option:

`You can only choose up to three metrics to display on talent visibility card.`

</td></tr><tr><td>

**Metric**

</td><td>

An application in the Talent Development suite for which you want to configure metrics. Options are as follows:-   **Aspirations**
-   **Conversations**
-   **Growth Plans**
-   **Learning**
-   **Mentoring**

</td></tr><tr><td>

**Order**

</td><td>

The sequential order in which your employee engagement metric appears in the Growth engagement widget.

</td></tr></tbody>
</table>**Parent Topic:**[Leader Hub reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/hr-service-delivery/td-lh-reference.md)

