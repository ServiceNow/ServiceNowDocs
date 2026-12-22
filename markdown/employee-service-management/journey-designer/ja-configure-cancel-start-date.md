---
title: Configure change date for journeys
description: Configure the Change start date in HR Service for a journey so users can see a Change date option in the journey and submit a date change request.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/journey-designer/ja-configure-cancel-start-date.html
release: australia
product: Journey Designer
classification: journey-designer
topic_type: task
last_updated: "2026-11-25"
reading_time_minutes: 2
breadcrumb: [Configure Journey designer features, Configure, Journey designer, Employee Journey Management, HR Service Delivery, Employee Service Management]
---

# Configure change date for journeys

Configure the Change start date in **HR Service** for a journey so users can see a **Change date** option in the journey and submit a date change request.

## Before you begin

Role required: admin or journey manager

## Procedure

1.  Navigate to **All** &gt; **Lifecycle Events** &gt; **Administration** &gt; **Manage Lifecycle Events**.

2.  To add employee requests to the event, open the Lifecycle Event and click the **Activity Sets** tab.

3.  Navigate to **Add New** &gt; **Employee Request**.

4.  On the form, fill in the fields.

<table id="table_gsz_qst_3lc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Title

</td><td>

Title that appears in the Action list menu of the journey. Enter `Change Date` to add the option to the action menu.

</td></tr><tr><td>

Description

</td><td>

Details about the option request.

</td></tr><tr><td>

Requester

</td><td>

Person who has access to view and make requests.-   **Opened for**: Person that the Lifecycle Events case was opened for.
-   **Subject person**: Person that is the subject of the LE case. \(This person may or may not be the same person that the request was opened for.\)


</td></tr><tr><td>

Category

</td><td>

Employee Requests category types.-   For the HR Service category type, see [HR services](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/hr-service-delivery/hr-service-administration.md).
-   For the Catalog Item category type, see [Service catalog items](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/servicenow-platform/c_IntroductionToCatalogItems.md).


</td></tr><tr><td>

HR Service

</td><td>

Requests and assistance that an HR organization provides its employees. Choose **Change Date** service from the look-up list to configure the option.

</td></tr><tr><td>

Catalog Item

</td><td>

Goods or services that are available for requests.

</td></tr><tr><td>

Active

</td><td>

Option that an employee or manager can select to make the request available.

</td></tr><tr><td>

Blocks activity set completion

</td><td>

-   When selected, the employee request must be completed before an activity set is marked as completed.
-   If unselected, the activity set completes if all the underlying activities are complete regardless of whether the employee request is fulfilled.


</td></tr><tr><td>

Activity Sets

</td><td>

Sets of activities that the employee request is available in. Add the activity set so the change of the date is applicable only for that stage.

</td></tr><tr><td>

Audience

</td><td>

Specific groups of users that have access to the employee request. For more information about these groups, see [Audiences](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/employee-experience-foundation/ecpro-audience.md).

</td></tr></tbody>
</table>5.  Click **Submit**.


## Result

The request card appears under respective stages in the **Activity Sets** tab.

## What to do next

Verify if the **Change Date** option is available for the journey.

**Parent Topic:**[Configure Journey designer features](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/journey-designer/jny-dsgnr-configuration.md)

**Related topics**  


[Change the date for journeys](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/journey-designer/ja-change-start-date.md)

