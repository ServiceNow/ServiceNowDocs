---
title: Set the job proficiency level automatically
description: Set the proficiency level automatically for the skills across jobs based on the skill level type and role group.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/talent-development-core/proficiency-autofill-config.html
release: brazil
product: Talent Development Core
classification: talent-development-core
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configuring Skills Foundation, Skills Foundation, Growth Experiences, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Set the job proficiency level automatically

Set the proficiency level automatically for the skills across jobs based on the skill level type and role group.

## Before you begin

The job level progression must have been defined. For more information, see [Creating a job level progression](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/talent-development-core/skills-int-job-level-progress.md).

Role required: sn\_skills\_int.admin

## About this task

**Note:** If no configuration is created for the proficiency level, the default configuration is applied to all the progressions.

## Procedure

1.  Navigate to **All** &gt; **Job Architecture** &gt; **Role Groups**.

2.  Select **Proficiency Autofill Configuration**.

3.  Select **New**.

4.  On the Proficiency autofill form, fill in the fields.

    For a description of the field values, see [Proficiency level autofill configuration form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/talent-development-core/proficiency-autofill-form.md).

5.  Select **Submit**.


## What to do next

Run the scheduled job **Role level skill proficiency autofill** to populate the proficiencies automatically.

