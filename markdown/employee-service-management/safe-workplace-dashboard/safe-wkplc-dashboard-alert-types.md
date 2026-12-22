---
title: Alert types used with the Safe Workplace Dashboard
description: Alert types define the ServiceNow Performance Analytics \(PA\) thresholds used to generate alerts on the Safe Workplace Dashboard. Alerts are generated from application data once per day.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/safe-workplace-dashboard/safe-wkplc-dashboard-alert-types.html
release: brazil
product: Safe Workplace Dashboard
classification: safe-workplace-dashboard
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Safe Workplace Dashboard, Safe Workplace, Health and Safety, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Alert types used with the Safe Workplace Dashboard

Alert types define the ServiceNow® Performance Analytics \(PA\) thresholds used to generate alerts on the Safe Workplace Dashboard. Alerts are generated from application data once per day.

|Alert type|Description|
|----------|-----------|
|Employees Want to Return|Uses Employee Readiness Surveys responses to calculate the number of people who are ready or mostly ready, and the number of people who are not sure or not ready to return.|
|PPE is low|Uses the Workplace PPE Inventory Management count of PPE assets to identify when the available inventory falls below a threshold.|
|Screening Rejections Low|Uses Employee Health Screening entry requests to calculate the number of people denied entry.|
|Active Contact Tracing Cases|Uses Contact Tracing cases to determine when the number of active cases is greater than the threshold.|

A user with the pa\_admin role can define additional alert types. For information about using Performance Analytics, see [Performance Analytics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/pa-overview.md).

**Parent Topic:**[Safe Workplace Dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/safe-workplace-dashboard/safe-workplace-dashboard.md)

