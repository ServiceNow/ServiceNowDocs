---
title: HR Service Delivery Portal UI Components
description: The ServiceNow HR Service Delivery Portal UI Components application contains common widgets, such as Direct Deposits, Holiday Calendar, Time Off Balances, and Total Rewards widgets that be used with any HR application.Add the HR Portal Components, such as Direct Deposits, Holiday Calendar, Time Off Balances, and Total Rewards widgets that can be used with any HR application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/hr-service-delivery/portal-components.html
release: brazil
product: HR Service Delivery
classification: hr-service-delivery
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [HR Service Delivery Advanced Integration with Oracle HCM, Integration of HR Service Delivery with third-party systems, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
solution_area: Employee Experience
solution_area_id: SOLU034
---

# HR Service Delivery Portal UI Components

The ServiceNow® HR Service Delivery Portal UI Components application contains common widgets, such as Direct Deposits, Holiday Calendar, Time Off Balances, and Total Rewards widgets that be used with any HR application.

## Application set up

You must have the HRSD Enterprise and Professional license to install the HR Service Delivery Portal UI Components application from ServiceNow Store.

## Add widgets to an HR application

Add the HR Portal Components, such as Direct Deposits, Holiday Calendar, Time Off Balances, and Total Rewards widgets that can be used with any HR application.

### Before you begin

Role required: sn\_hr\_oracle\_adv.admin, sn\_hr\_workday.admin

### Procedure

1.  Navigate to **Service Portal** &gt; **Widgets**.

2.  Embed the HR Portal Components widget in the main widget of your application by passing the source.

    A source refers to the system of data for these widgets, for example, Oracle or Workday. The HR Service Delivery Portal UI Components application uses scripted extension points to provide an implementation to fetch data based on the source that is passed through outer widgets. For more information on how to embed widgets, see [Embedded widgets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/c_NestedWidgets.md).


