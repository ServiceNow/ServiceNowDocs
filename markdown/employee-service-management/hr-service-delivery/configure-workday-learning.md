---
title: Configure HR Service Delivery Integration with Workday Learning
description: Pull Workday learning tasks or to-dos on regular scheduled basis or on manual basis for provided date range into ServiceNow instance. This allows the employees to view all their to-dos in a single place, Employee Center.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/hr-service-delivery/configure-workday-learning.html
release: brazil
product: HR Service Delivery
classification: hr-service-delivery
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [HR Service Delivery Integration with Workday Learning, Integration of HR Service Delivery with third-party systems, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Configure HR Service Delivery Integration with Workday Learning

Pull Workday learning tasks or to-dos on regular scheduled basis or on manual basis for provided date range into ServiceNow instance. This allows the employees to view all their to-dos in a single place, Employee Center.

## Application setup

-   Activate the HR Service Delivery Integration with Workday Learning application from ServiceNow Store. This automatically activates the Workday HR Spoke.
-   Set up [Workday Learning Spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/wd-learning-setup.md).
-   Activate the HR Service Delivery Integrations Framework from ServiceNow Store. HR Service Delivery Integration with Workday Learning uses Enterprise Service Management Integrations Framework to pull tasks from Workday Learning into ServiceNow. For more information on HR Service Delivery Integrations Framework, see [Enterprise Service Management Integrations Framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/hr-service-delivery/hr-integrations-framework.md).


## Schedule flow activation

Activate and run the Trigger Workday Learning Integration that pulls tasks into ServiceNow. For more information, see [Activate schedule flows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/hr-service-delivery/activating-flows-workday-learning.md).

