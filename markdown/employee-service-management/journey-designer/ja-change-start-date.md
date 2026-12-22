---
title: Change the date for journeys
description: Update a journeys date when the planned date changes after the journey has already been initiated.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/journey-designer/ja-change-start-date.html
release: brazil
product: Journey Designer
classification: journey-designer
topic_type: task
last_updated: "2026-11-25"
reading_time_minutes: 1
breadcrumb: [Work with journeys in Employee Center, Use, Journey designer, Employee Journey Management, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Change the date for journeys

Update a journeys date when the planned date changes after the journey has already been initiated.

## Before you begin

Ensure that the Lifecycle Event is configured with a **Change Date** HR service task within the appropriate journey stage.

Role required: You must have permission to access the associated journey or lifecycle event.

## Procedure

1.  In the Employee Center portal, click **Journeys**.

2.  Select the journey for which you want to change the date.

3.  From the more options \(\[Omitted image "viewmenu.png"\] Alt text: More options menu of three vertical dots.\) select **Change Date**.

4.  On the **Change Date** dialog, enter the details.

5.  Click **Submit**.

    **Note:** Updating the journey start date automatically updates lifecycle event tasks based on how the triggers are configured, while only the journey accelerator tasks configured with the relative due date trigger type `journey context employee.employeeStartDate` are updated as part of this process.


**Parent Topic:**[Managers, mentors, and employees work with journeys in the Employee Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/journey-designer/jny-working-with-journeys.md)

