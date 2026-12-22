---
title: Now Assist Virtual Agent topics for HR Service Delivery Advanced Integration with Oracle HCM
description: You can use the Now Assist Virtual Agent topics in Employee Center to place requests, for example, apply for a time off or update your details from the Oracle HCM system in Employee Center.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/hr-service-delivery/na-va-oracle.html
release: brazil
product: HR Service Delivery
classification: hr-service-delivery
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [HR Service Delivery Advanced Integration with Oracle HCM, Integration of HR Service Delivery with third-party systems, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Now Assist Virtual Agent topics for HR Service Delivery Advanced Integration with Oracle HCM

You can use the Now Assist Virtual Agent topics in Employee Center to place requests, for example, apply for a time off or update your details from the Oracle HCM system in Employee Center.

## Virtual Agent topics for HR Service Delivery Advanced Integration with Oracle HCM Overview

To access and use the Virtual Agent topics, verify the following:

-   [Configure the ServiceNow Otto for HRSD Virtual Agent topics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/now-assist-for-hrsd/config-va-topics.md)
-   Role required: sn\_hr\_oracle\_adv.admin

## Available Spoke Subflows for Virtual Agent topics for HR Service Delivery Advanced Integration with Oracle HCM

<table id="table_wkg_4nx_r2c"><thead><tr><th>

Virtual Agent Topic

</th><th>

Feature Name

</th><th>

Service Name

</th><th>

Subflow

</th></tr></thead><tbody><tr><td>

Lookup Worker Profile

</td><td>

Worker Management

</td><td>

Get Worker

</td><td>

Oracle HCM - Retrieve Worker Profile

</td></tr><tr><td rowspan="2">

Request Time Off

</td><td rowspan="4">

Leave Management

</td><td>

Time off balance

</td><td>

Oracle HCM - Get Time off balance

</td></tr><tr><td>

Create Time Off Request

</td><td>

Oracle HCM - Request Time Off

</td></tr><tr><td>

Get Time Off Balance

</td><td>

Time Off Balance

</td><td>

Oracle HCM - Get Time Off Balance

</td></tr><tr><td>

Get Holiday Calendar

</td><td>

Holiday Calendar

</td><td>

Oracle HCM - Get Employee Holiday Calendar

</td></tr><tr><td>

Get Total Rewards

</td><td rowspan="2">

Benefits Management

</td><td>

Total Rewards

</td><td>

Oracle HCM - Get Total Rewards

</td></tr><tr><td>

Lookup Benefits Enrollments

</td><td>

Get Benefits

</td><td>

Oracle HCM - Lookup Benefits Enrollments

</td></tr><tr><td>

Get User Pay Checks

</td><td>

Payroll Management

</td><td>

Get Paychecks

</td><td>

Oracle HCM - Get Employee Paychecks

</td></tr><tr><td>

Lookup Feedback

</td><td>

Feedback Management

</td><td>

Get Feedback

</td><td>

Oracle HCM - Lookup Feedback

</td></tr><tr><td rowspan="2">

-   Update Email Address
-   Update Address
-   Update Phone Number
-   Update Date of Birth
-   Update Blood Type

</td><td>

Human Capital Management

</td><td>

Update Personal Details

</td><td>

Oracle HCM - Update Personal Details

</td></tr><tr><td>

Worker Management

</td><td>

Get Worker

</td><td>

Oracle HCM - Retrieve Worker Profile

</td></tr></tbody>
</table>## Lookup Worker Profile

The Lookup Worker Profile Virtual Agent topic enables you to view the profile of a coworker. From Employee Center, open a chat window and type in key words, for example, worker profile. After you have specified the details of coworkers, worker profile details of one or more users are displayed.

\[Omitted image "sf-lookup-profile1.png"\] Alt text: Lookup Worker Profile 1 \[Omitted image "sf-lookup-profile2.png"\] Alt text: Lookup Worker Profile 2

## Update Personal Details

You can update personal details in Virtual Agent using one of the following topics in Employee Center from the Oracle HCM system.

-   Update Address
-   Update Date of Birth
-   Update Email Address
-   Update Phone Number

## Get User Paychecks

The Get User Paychecks Virtual Agent topic enables you to view your payslip details. From Employee Center, open a chat window and type in key words, for example, get payslips. After you provide the required details such as start date and end date, your payslip summary, in the form of pay period, gross pay, deductions, and net pay are displayed. A detailed breakdown of deductions is also displayed.

\[Omitted image "sf-get-paychecks.png"\] Alt text: Get User Paychecks

## Get Total Rewards

The Get Total Rewards Virtual Agent topic enables you to view your rewards. From Employee Center, open a chat window and type in key words, for example, rewards.

\[Omitted image "sf-get-total-rewards.png"\] Alt text: Get Total Rewards

## Get Time Off Balance

The Get Time Off Balance Virtual Agent topic enables you to view your leave balance. From Employee Center, open a chat window and type in key words, for example, leave balance.

\[Omitted image "sf-timeoff.png"\] Alt text: Get TimeOff

## Request Time Off

The Request Timeoff Virtual Agent topic enables you to apply for leaves. From Employee Center, open a chat window and type in key words, for example, request time off. After you have specified required details such as start date and end date, the time off request is sent to the Oracle HCM system.

\[Omitted image "sf-requestoff-1.png"\] Alt text: Request Time Off 1 \[Omitted image "sf-requestoff-2.png"\] Alt text: Request Time Off 2

## Get Holiday Calendar

The Get Holiday Calendar Virtual Agent topic enables you to view your holiday calendar. From Employee Center, open a chat window and type in key words, for example, holiday calendar. After specifying the calendar year, the holiday calendar appears in the chat.

\[Omitted image "sf-calendar-1.png"\] Alt text: Get Holiday Calendar 1 \[Omitted image "sf-calendar-2.png"\] Alt text: Get Holiday Calendar 2

## Lookup Benefit Enrolments

The Lookup Benefit Enrolments Virtual Agent topic enables you to view your benefit programs such as medical, 401\(k\) and so on, in Employee Center from the Oracle HCM system. From Employee Center, open a chat window and type in key words, for example, Lookup Benefit Enrolments. Your benefit programs, if available, are displayed.

## Lookup Feedback

The Lookup Feedback Virtual Agent topic enables you to view feedback you have received from other employees in Employee Center from the Oracle system. From Employee Center, open a chat window and type in key words, for example, Lookup Feedback. Your feedback, if available, is displayed.

