---
title: Schedule a growth conversation in Career Conversations
description: Use the Career Conversations app to simultaneously create and schedule a one-time or recurring conversation with your employee or manager. For each conversation you schedule, discuss the employee's growth and development as a professional within your organization.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/career-conversations/egd-act-schd-growth-conversation.html
release: brazil
product: Career Conversations
classification: career-conversations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Using the Career Conversations application, Career Conversations, Growth Experiences, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Schedule a growth conversation in Career Conversations

Use the Career Conversations app to simultaneously create and schedule a one-time or recurring conversation with your employee or manager. For each conversation you schedule, discuss the employee's growth and development as a professional within your organization.

## Before you begin

You must install the Career Conversations application to access it from the Employee Center.

You must provide your employees with a license to enable access to the Career Conversations app. For more information about employee licensing, refer to [License Talent Development Core users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/talent-development-core/egd-employee-profile-licensing.md).

You must configure integration between the Career Conversations application and Microsoft® Outlook®. This integration enables you to view your employee or manager's calendar as it appears in Microsoft Outlook so you can schedule a meeting for your conversation during the conversation creation process. For more information about the integration process with Microsoft Outlook, refer to [Integrating with Microsoft Outlook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/integrating-with-microsoft-outlook.md).

You must update system properties to enable integration between the Career Conversations application and Microsoft Outlook. For more information about updating the required system properties, refer to [Set system properties for Microsoft Outlook integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/career-conversations/egd-admin-sys-properties-outlook.md).

Role required: employee \[sn\_egd\_act.employee\] or manager \[sn\_egd\_act.manager\]

## Procedure

1.  Navigate to **All** &gt; **Self-Service** &gt; **Employee Center**.

2.  Use the navigation path that corresponds to your role within your organization to access the Career Conversations app.

    |Role|Path|
    |----|----|
    |**Employee**|**Your career** &gt; **Conversations**|
    |**Manager**|**Your team** &gt; **Conversations**|

3.  Select the **Schedule conversation** button.

    The Schedule a conversation panel appears.

4.  In the panel, set the following fields.

<table id="table_ldg_2nb_vxb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Have this conversation with

</td><td>

The employee or manager with whom you want to converse.

</td></tr><tr><td>

Conversation title

</td><td>

Name of the conversation. Depending on your role within your organization, this field is automatically set to one of the following options:-   **Conversation with &lt;employee first name&gt;**
-   **Conversation with &lt;manager first name&gt;**
You can change the value.

</td></tr><tr><td>

Date

</td><td>

Date of the conversation. The format is `<YYYY-MM-DD>`. You can use the **Show Calendar for Date** icon to select a date.

</td></tr><tr><td>

Start

</td><td>

The time at which the meeting starts. You can use the calendar that appears in this panel to determine availability for the date you specified in the **Date** field.

</td></tr><tr><td>

End

</td><td>

The time at which the meeting ends. You can use the calendar that appears in this panel to determine availability for the date you specified in the **Date** field.

</td></tr><tr><td>

Reoccurs

</td><td>

The frequency at which the conversation occurs.

</td></tr></tbody>
</table>5.  Select **Send invite**.


## Result

A meeting for a conversation is scheduled on both yours and the recipient's calendar in Microsoft Outlook.

## What to do next

Update the agenda for your upcoming conversation by using an option that corresponds to your role within your organization:

-   **Employees**

    Use the Your conversations widget to access the conversation you created.

-   **Managers**
    -   Use the Your team's conversations widget to access the conversation you created.
    -   Use the Coming up soon widget to access the conversation you created if it transpires within one week.
-   **Employees and managers**

    Use the link in the meeting invitation email.


**Parent Topic:**[Using the Career Conversations application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/career-conversations/egd-activities-use.md)

