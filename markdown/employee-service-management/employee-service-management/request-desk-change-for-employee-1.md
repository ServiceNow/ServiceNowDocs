---
title: Create a move request on behalf of an employee
description: Create a move request on behalf of an employee from the application directly instead of using the Workplace Service Portal.
locale: en-US
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a move request on behalf of an employee

Create a move request on behalf of an employee from the application directly instead of using the Workplace Service Portal.

## Before you begin

Role required: sn\_wsd\_move.manager

## About this task

Specify the current location or current desk that the employee is moving from, and the target location or target desk that the employee is moving to. Select the date of movement and the reason for moving. You can also provide extra information related to the move if required.

## Procedure

1.  Navigate to **All** &gt; **Workplace Move Management** &gt; **Move requests**.

2.  Click **Create new**.

3.  On the form, fill in the fields.

<table id="table_u5n_ysb_qqb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr id="onbehalfof"><td>

On behalf of

</td><td>

Name of the employee for who you are raising the move request. If you are raising the move request for yourself, select your name.

</td></tr><tr id="requestedmovedate"><td>

Requested move date

</td><td id="requestedmovedatedesc">

Date on which the movement must be completed. Select a date from the calendar.

</td></tr><tr id="movereason"><td>

Move reason

</td><td id="movereasondesc">

Reason for moving from the current location. Select from the list of available reasons.

</td></tr><tr><td>

**From:**

</td><td>

 

</td></tr><tr id="fromregion"><td>

Region

</td><td>

Region where the current desk is located.

</td></tr><tr id="fromsite"><td>

Site

</td><td>

Site where the current desk is located.

</td></tr><tr id="fromcampus"><td>

Campus

</td><td>

Campus in which the current desk is located.

</td></tr><tr id="frombuilding"><td>

Building

</td><td>

Building in which the current desk is located.

</td></tr><tr id="fromfloor"><td>

Floor

</td><td>

Floor on which the current desk is located.

</td></tr><tr><td>

Neighborhood

</td><td>

Neighborhood in which the current desk is located.This field is applicable only when the move case is created from Scenario Planning.

</td></tr><tr id="fromspace"><td>

Space

</td><td>

Space in which the current desk is located.

</td></tr><tr><td>

**To:**

</td><td>

 

</td></tr><tr id="toregion"><td>

Region

</td><td>

Region where the target desk is located.

</td></tr><tr id="tosite"><td>

Site

</td><td>

Site where the target desk is located.

</td></tr><tr id="tocampus"><td>

Campus

</td><td>

Campus in which the target desk is located.

</td></tr><tr id="tobuilding"><td>

Building

</td><td>

Building in which the target desk is located.

</td></tr><tr id="tofloor"><td>

Floor

</td><td>

Floor on which the target desk is located.

</td></tr><tr><td>

Neighborhood

</td><td>

Neighborhood in which the target desk is located.This field is applicable only when the move case is created from Scenario Planning.

</td></tr><tr id="tospace"><td>

Space

</td><td>

Space in which the target desk is located.

</td></tr><tr id="moveitems"><td>

What should be moved?

</td><td>

Items to be moved from the current desk to the target desk.

</td></tr><tr id="notes"><td>

Additional notes

</td><td id="notesdesc">

Extra information regarding the move request.

</td></tr></tbody>
</table>4.  Click **Submit**.


## Result

The move request is submitted to change the employee's desk. If there are personal items such as communication equipments, ergonomic furniture, or any personal belongings to be moved to the new location, then the **Move personal items** workplace service-related service activities are performed.

If the state is set to Closed incomplete, it means that the move request could not be completed due to various reasons. As a manager, you can review if there are any conflicts with the move request in the Conflicts review related list.

## What to do next

To view and monitor move requests created by you on behalf of an employee or for yourself, see [View move requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/view-move-requests.md).

**Parent Topic:**[Managing Workplace Move Management requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-mov-mgmt-setup.md)

**Related topics**  


[Raise a move request for a space change]()

[Update a move request workplace service]()

[Update a move-related workplace service record producer]()

[Create a move-related knowledge base article]()

[Review move conflicts]()

