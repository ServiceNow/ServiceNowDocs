---
title: Activate an HR flow
description: HR flows help automate task and case creation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/hr-service-delivery/activate-hr-flow.html
release: brazil
product: HR Service Delivery
classification: hr-service-delivery
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [HR flows and triggers, HR Administration, Configure, Case and Knowledge Management, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Activate an HR flow

HR flows help automate task and case creation.

## Before you begin

Role required: admin

## About this task

There are three HR flows installed with the Human Resources: Core application.

-   New Hire on Boarding Case Trigger HR Profile
-   New Hire on Boarding Case Trigger Job
-   Case Trigger Custom Condition

Activation is immediate. These flows create an HR case adding an entry in the HR Lifecycle Events Case \[sn\_hr\_le\_case\] table. If multiple flows are active at the same time, there is a high probability of creating duplicate records and cases.

**Note:** Only one of these flows should be active at any given time for a particular lifecycle event.

## Procedure

1.  Navigate to **All** &gt; **Process Automation** &gt; **Flow Designer**.

2.  Open the flow you want to activate.

3.  Click the **Activate** button.


**Parent Topic:**[HR flows and triggers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/hr-service-delivery/hr-flows-and-triggers.md)

