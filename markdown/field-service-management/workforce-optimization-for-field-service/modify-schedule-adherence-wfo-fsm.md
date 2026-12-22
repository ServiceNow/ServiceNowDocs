---
title: Modify schedule adherence and conformance formulas by using extension points
description: Configure and adjust the schedule adherence and conformance formulas using scripted extension points so that you can customize their calculations for your organization.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/workforce-optimization-for-field-service/modify-schedule-adherence-wfo-fsm.html
release: brazil
product: Workforce Optimization for Field Service
classification: workforce-optimization-for-field-service
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Set up scheduling, Workforce Optimization, Set up workforce, Configure, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Modify schedule adherence and conformance formulas by using extension points

Configure and adjust the schedule adherence and conformance formulas using scripted extension points so that you can customize their calculations for your organization.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **System Extension Points** &gt; **Scripted Extension Points**.

2.  Search for `sn_shift_planning.ScheduleAdherenceExtPt`.

3.  On the form banner, click the link here to edit the record.

4.  To create your extension point script, click Create Implementation in the related links.

5.  To create your extension point script, click **Create Implementation** in the related links.

6.  Modify the formulas for calculating the schedule adherence and conformance in the `getAdherencePercentage` and `getConformancePercentage` methods.

7.  Click **Update**.


## Result

The schedule adherence and conformance calculations are based on the formulas in the implementation.

