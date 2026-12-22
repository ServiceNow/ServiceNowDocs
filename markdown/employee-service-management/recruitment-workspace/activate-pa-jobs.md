---
title: Activate the performance analytics jobs in Hiring Experiences
description: Activate the performance analytics \(PA\) jobs to create an uninterrupted flow of job requisition updates by their states in the Recruitment workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/recruitment-workspace/activate-pa-jobs.html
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

# Activate the performance analytics jobs in Hiring Experiences

Activate the performance analytics \(PA\) jobs to create an uninterrupted flow of job requisition updates by their states in the Recruitment workspace.

## Before you begin

Role required: sn\_ta\_hiring\_core.admin

## Procedure

1.  Navigate to **All** &gt; **Platform Analytics Administration** &gt; **Indicators** &gt; **Automated Indicators**.

2.  Run the following PA jobs first for historical data collection and then for daily data collection.

    -   **\[TA Job Requisition\] Unassigned** indicator
    -   **\[TA Job Requisition\] On hold and assigned to me** indicator
    -   **\[TA Job Requisition\] Assigned to me** indicator

## Result

You have set the performance analytics jobs to create a flow of daily data updates of the job requisitions by their states.

**Parent Topic:**[Configuring Recruitment Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/recruitment-workspace/config-recruitment.md)

