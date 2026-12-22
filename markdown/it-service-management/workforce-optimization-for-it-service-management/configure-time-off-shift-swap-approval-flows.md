---
title: Configure the due date logic for shift approval flows
description: As an administrator, you can configure the due date logic for the time-off request and shift-swap request approval flows.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/workforce-optimization-for-it-service-management/configure-time-off-shift-swap-approval-flows.html
release: brazil
product: Workforce Optimization for IT Service Management
classification: workforce-optimization-for-it-service-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Setting up, Scheduling, Workforce Optimization for ITSM, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure the due date logic for shift approval flows

As an administrator, you can configure the due date logic for the time-off request and shift-swap request approval flows.

## Before you begin

**Important:** Starting with the Brazil release, Workforce Optimization for ITSM is being prepared for future deprecation. It will be hidden and no longer installed on new instances but will continue to be supported. For details, see the [Deprecation Process \[KB0867184\]](https://support.servicenow.com/kb_view.do?sysparm_article=KB0867184) article in the Now Support Knowledge Base.

Make sure that your application is in the Shift Planning scope.

Role required: admin

## About this task

You can configure the flows to restrict who can approve the requests. For example, you can set it to only the manager of the agent's primary assignment group who can approve them. If the agent submits the request for approval within two days before the agent time-off start date, then the request for approval is auto-rejected.

## Procedure

1.  Navigate to **All** &gt; **Process Automation** &gt; **Flow Designer**.

    Each flow has a requester and an approver workflow.

2.  Configure the due date logic for the Time-off request flow.

<table id="table_phs_ffg_4tb"><thead><tr><th>

If

</th><th>

Then

</th><th>

Reference image

</th></tr></thead><tbody><tr><td>

**The requester is one of the managers**

</td><td>

The request is auto-approved.

</td><td>

\[Omitted image "timeoff-request-autoapprove.png"\] Alt text: Time-off request auto-approval

</td></tr><tr><td>

**The requester is the agent**

</td><td>

Enter the due date to approve the request.1.  Open **Else** &gt; **Ask For Approval** flow.
2.  In the **Due Date** field, select the down arrow icon \(\[Omitted image "down-arrow-icon.png"\] Alt text: Down arrow icon\).
3.  In the **Due Date** script window, update the value in the **dueDate.addDaysUTC\(-2\);** parameter to the number of days you want to set the due date for approval.
4.  Select **Done**.


</td><td>

\[Omitted image "time-off-ask-approval.png"\] Alt text: Time-off ask for approval flow

</td></tr></tbody>
</table>3.  Configure the due date for the Swap request approval flow.

<table id="table_ek2_lfg_4tb"><thead><tr><th>

If

</th><th>

Then

</th><th>

Reference image

</th></tr></thead><tbody><tr><td>

**The shift-swap requester is one of the managers**

</td><td>

The request is auto-approved.

</td><td>

\[Omitted image "shift-swap-auto-approval.png"\] Alt text: Shift-swap auto approval

</td></tr><tr><td>

**The shift-swap requester is an agent \(Requestee\)** and the **The shift-swap approver is the manager**

</td><td>

Enter the due date for the requestee agent to approve.

1.  Open **Else** &gt; **Ask For Approval**- Ask for Approval from Requestee Agent flow.
2.  In the **Due Date** field, select the down arrow icon \(\[Omitted image "down-arrow-icon.png"\] Alt text: Down arrow icon\).
3.  In the **Due Date** script window, updated the value in the **dueDate.addDaysUTC\(-2\);** parameter to the number of days you want to set the due date for approval.
4.  Select **Done**.
 Enter the due date to approve the request.

1.  Open **Ask For Approval** - Ask for an approval from Managers and additional managers of both the agents flow.
2.  In the **Due Date** field, select the down arrow icon \(\[Omitted image "down-arrow-icon.png"\] Alt text: Down arrow icon\).
3.  In the **Due Date** script window, updated the value in the **dueDate.addDaysUTC\(-2\);** parameter to the number of days you want to set the due date for approval.
4.  Select **Done**.


</td><td>

Enter the due date for the requestee agent to approve.\[Omitted image "shift-swap-request-approval.png"\] Alt text: Shift swap request approval

 Enter the due date to approve the request.\[Omitted image "swap-request-manager-approval.png"\] Alt text: Swap request manager approval

</td></tr></tbody>
</table>
**Parent Topic:**[Setting up Scheduling in Workforce Optimization for ITSM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/workforce-optimization-for-it-service-management/setup-scheduling-configurable-workforce-optimization-itsm.md)

**Related topics**  


[Build your first flow in Flow Designer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/build-your-first-flow.md)

