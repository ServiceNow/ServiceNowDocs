---
title: Create a visitor badge template
description: Create an HTML template that can be used to print badges for your workplace locations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/workplace-visitor-management/create-visitor-badge-template.html
release: brazil
product: Workplace Visitor Management
classification: workplace-visitor-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Configure, Workplace Visitor Management, Workplace Service Delivery, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a visitor badge template

Create an HTML template that can be used to print badges for your workplace locations.

## Before you begin

Role required: sn\_wsd\_core.admin

## Procedure

1.  Navigate to **All** &gt; **Workplace Visitor Management** &gt; **Administration** &gt; **Visitor badge templates**.

2.  On the Html Templates list, select **New**.

3.  On the form, fill in the fields.

<table id="table_cqn_btg_42c"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the HTML template record.

</td></tr><tr><td>

Body

</td><td>

Body of the HTML template.You can use the source code icon \(**&lt;&gt;**\) to edit the HTML code of the body.

You can select fields from the **Select variables** option to add them as variables to the HTML body.

</td></tr><tr><td>

Table

</td><td>

Table that variables for the template are picked from.The Visitor Registration \[sn\_wsd\_visitor\_visitor\_registration\] table is selected by default.

</td></tr><tr><td>

Order

</td><td>

Order of the visitor badge template. A template with a lower order is selected first.

</td></tr><tr><td>

Paper size

</td><td>

Paper size that is used to print the badge.

</td></tr></tbody>
</table>4.  In the **Apply if** field, add conditions for when the badge template is applicable.

    For more information about conditions, see [Condition builder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/c_ConditionBuilder.md).

    For example, `Visitor type is Client` specifies that the badge is printed for clients.

5.  Select **Submit**.

    The badge template record is created.


## What to do next

Assign the badge template to a workplace location. For more information, see [Assign badge templates to a workplace location](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-visitor-management/assign-badge-location.md).

-   **[Assign badge templates to a workplace location](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-visitor-management/assign-badge-location.md)**  
Assign a badge template to a workplace location.

**Parent Topic:**[Configuring Workplace Visitor Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-visitor-management/configure-visitor-mgmt.md)

**Related topics**  


[Install Workplace Visitor Management]()

[Create a visitor policy]()

[Create a record producer for visitor management]()

[Configure a visitor type]()

[Configure visit requirements]()

[Configure the frequency of email notifications]()

[Configuring Workplace Visitor Management for Workplace Services Kiosk]()

[Quick start test for Workplace Visitor Management]()

