---
title: Map task types in Recruitment workspace
description: Map tasks with its corresponding task types in the Universal Task to select and assign in the Recruitment workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/recruitment-workspace/config-task-mapping.html
release: brazil
product: Recruitment Workspace
classification: recruitment-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, Recruitment Workspace, Hiring Experiences, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Map task types in Recruitment workspace

Map tasks with its corresponding task types in the Universal Task to select and assign in the Recruitment workspace.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Interceptors**.

2.  In the Interceptors list, select **Applicant Task Rule**.

3.  In the Answers section, select the required answer you want to map to a task type.

4.  In the **Target URL** field, set the `sysparm_type` and the `sysparm_label` to your required task type and select **Update**.

5.  Select **New** and select **Ask the user to make a selection based on SNC choice list** to create a new answer option.

6.  In the Answer new record form, fill in the fields, and select **Submit**.

    For a description of the field values, see [Task mapping form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/recruitment-workspace/answer-record-ta.md).


## Result

You've mapped a task to a task type.

**Parent Topic:**[Configuring Recruitment Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/recruitment-workspace/config-recruitment.md)

