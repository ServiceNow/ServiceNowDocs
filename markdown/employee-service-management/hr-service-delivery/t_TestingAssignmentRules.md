---
title: Test an assignment rule
description: You can test a new assignment rule to verify that it works as intended.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/hr-service-delivery/t\_TestingAssignmentRules.html
release: brazil
product: HR Service Delivery
classification: hr-service-delivery
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Assignment and matching rules in HR, HR Service Delivery case assignment, HR Administration, Configure, Case and Knowledge Management, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Test an assignment rule

You can test a new assignment rule to verify that it works as intended.

## Before you begin

Role required: sn\_hr\_core.admin

## Procedure

1.  Create a new HR case.

2.  Fill in the fields with data that matches the assignment rule conditions.

3.  Submit the HR case.

4.  Reopen the case and check that the correct assignment information was added.


## What to do next

If the correct assignment information was not added, check to see whether you are using HR skills and if the user has the required skills.

**Note:** Assignment groups are assigned at the time an HR case is created from the HR case form. Once the State is changed to Ready, an agent is assigned. When an HR case is created from the Employee Service Center, an HR agent is assigned immediately.

-   **HR Administration** &gt; **HR Services** &gt; **HR Templates**: Look at the template that corresponds to the assignment rule to see what skills, if any, are required.
-   **HR Administration** &gt; **Manage Roles** &gt; **Manage HR Skills**: Find the HR user assigned to the case and click the **Skills: \#** button to see whether the required skill is assigned. If not, check the box to assign it, and click **Save**.

After verifying that the necessary skills are assigned to the correct users, test the assignment rule again.

**Parent Topic:**[Assignment and matching rules in HR]()

**Related topics**  


[HR Administration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/hr-service-delivery/c_AdministerHRServiceManagement.md)

