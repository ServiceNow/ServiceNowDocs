---
title: Planning attribute form
description: Use the Planning attribute form fields to modify a planning attribute.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/project-management/planning-attributes-form.html
release: brazil
product: Project Management
classification: project-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Form field information for Project Management, Project Management reference, Project Management, Project Portfolio Management, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Planning attribute form

Use the Planning attribute form fields to modify a planning attribute.

<table id="table_z14_vbg_cxb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Attribute type

</td><td>

Attribute type list.-   Resource: To use the attribute for resources or financials for your project.
-   Task: To use the attribute to generate labor costs only.

</td></tr><tr><td>

Attribute name

</td><td>

Name of the attribute.

</td></tr><tr><td>

Enable for resource management

</td><td>

Option to enable the attribute for resource planning.This option is selected by default.

</td></tr><tr><td>

Enable for financials

</td><td>

Option to enable/disable the attribute for financial planning.**Note:**

-   To enable an attribute for financials, it should be enabled for resource management.
-   To disable an attribute for financials for an ongoing project: Delete all the existing labor cost plans, disable the attribute for financials, and regenerate labor cost plans.

</td></tr><tr><td>

Attribute table

</td><td>

The default attribute table is the Employee Profile from which the attribute sources the information.

</td></tr><tr><td>

Attribute field

</td><td>

Element name from the Employee Profile table to define the attribute.Relevant lookup tables for the selected field value are displayed in the Planning attribute column configurations table after saving the form.

Enter the respective field names of the columns to activate the attribute.

</td></tr><tr><td>

Active

</td><td>

Option to activate and use the attribute for planning.

</td></tr><tr><td>

Task attribute table and field

</td><td>

Table name and field value for a task attribute.This field is visible only while creating a Task type attribute.

</td></tr></tbody>
</table>**Parent Topic:**[Form field information for Project Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-management/form-field-information-for-project-management.md)

**Related topics**  


[Create or edit planning attributes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-management/configure-planning-attributes.md)

