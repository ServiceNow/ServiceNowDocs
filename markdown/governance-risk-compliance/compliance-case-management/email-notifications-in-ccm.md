---
title: Email notifications in Compliance Case Management
description: Email notifications are sent by the Compliance Case Management application at different stages of the compliance case and compliance request workflows.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/compliance-case-management/email-notifications-in-ccm.html
release: brazil
product: Compliance Case Management
classification: compliance-case-management
topic_type: reference
last_updated: "2026-12-02"
reading_time_minutes: 3
breadcrumb: [Reference, Compliance Case Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Email notifications in Compliance Case Management

Email notifications are sent by the Compliance Case Management application at different stages of the compliance case and compliance request workflows.

## Email notifications

An admin can modify email notifications to change when to send it, who receives it, and what it contains. For more information, see [Create an email notification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_CreateANotification.md).

The following table describes the notifications, recipients, and the associated conditions provisioned in the Compliance Case Management application.

-   **Compliance case notifications**

    Sent to notify users when a compliance case is assigned to an assignment group or to an analyst.

<table id="table_compliance_case_notifications_ccm"><thead><tr><th>

Notification

</th><th>

Purpose

</th><th>

Triggering conditions

</th><th>

Recipient and roles

</th></tr></thead><tbody><tr><td>

Notify Assignment Group - Case Creation

</td><td>

Informs the members of an assignment group that a compliance case has been assigned to their group.

</td><td>

Sent when a case assignment group event is fired for a compliance case.

</td><td>

Recipient: assignment\_group

 Roles: Compliance case analyst with sn\_comp\_case.compliance\_case\_analyst role

</td></tr><tr><td>

Notify Case Analyst - Case Creation

</td><td>

Informs the analyst that a compliance case has been assigned to them.

</td><td>

Sent when a case analyst notification event is fired for a compliance case.

</td><td>

Recipient: assigned\_to

 Roles: Compliance case analyst with sn\_comp\_case.compliance\_case\_analyst role

</td></tr></tbody>
</table>-   **Compliance request notifications**

    Sent to notify users when a compliance request is assigned, approved, or rejected.

<table id="table_compliance_request_notifications_ccm"><thead><tr><th>

Notification

</th><th>

Purpose

</th><th>

Triggering conditions

</th><th>

Recipient and roles

</th></tr></thead><tbody><tr><td>

Notify Assignment Group-Request Creation

</td><td>

Informs the members of an assignment group that a compliance request has been assigned to their group.

</td><td>

Sent when a case assignment group event is fired for a compliance request.

</td><td>

Recipient: assignment\_group

 Roles: Compliance case analyst with sn\_comp\_case.compliance\_case\_analyst role

</td></tr><tr><td>

Notify Case Analyst - Request Creation

</td><td>

Informs the analyst that a compliance request has been assigned to them.

</td><td>

Sent when a case analyst notification event is fired for a compliance request.

</td><td>

Recipient: assigned\_to

 Roles: Compliance case analyst with sn\_comp\_case.compliance\_case\_analyst role

</td></tr><tr><td>

Request is assigned to Approver

</td><td>

Informs the approver that a compliance request approval task has been assigned to them.

</td><td>

Sent when an approval event is fired.Condition: Approval is for a compliance request and its state is Requested.

</td><td>

Recipient: approver

 Roles: Any user who is assigned as the approver

</td></tr><tr><td>

Notify requester of request approval

</td><td>

Informs the requester that the compliance request has been approved.

</td><td>

Sent when a record is inserted or updated.Condition: State changes to Approved for a compliance request.

</td><td>

Recipient: opened\_by, requested\_on\_behalf\_of

 Roles: Compliance case business user with sn\_comp\_case.compliance\_case\_business\_user role or GRC employee user with sn\_grc\_emp\_user.grc\_employee role

</td></tr><tr><td>

Notify requester of request rejection

</td><td>

Informs the requester that the compliance request has been rejected.

</td><td>

Sent when a record is inserted or updated.Condition: State changes to Rejected for a compliance request.

</td><td>

Recipient: opened\_by, requested\_on\_behalf\_of

 Roles: Compliance case business user with sn\_comp\_case.compliance\_case\_business\_user role or GRC employee user with sn\_grc\_emp\_user.grc\_employee role

</td></tr></tbody>
</table>-   **Action task notifications**

    Sent to notify users when an action task is assigned to them, to their assignment group, or to them for review.

<table id="table_action_task_notifications_ccm"><thead><tr><th>

Notification

</th><th>

Purpose

</th><th>

Triggering conditions

</th><th>

Recipient and roles

</th></tr></thead><tbody><tr><td>

Notify Case Owner - Action Task

</td><td>

Informs the assignee that an action task has been assigned to them, with its due date.

</td><td>

Sent when a record is inserted or updated.Condition: Assigned to is set or changed.

</td><td>

Recipient: assigned\_to

 Roles: Compliance case business user with sn\_comp\_case.compliance\_case\_business\_user role

</td></tr><tr><td>

Notify Case Analyst - Action Task

</td><td>

Informs the analyst that an action task on their compliance case has been assigned to them for review.

</td><td>

Sent when a record is inserted or updated.Condition: State changes to Review.

</td><td>

Recipient: parent.assigned\_to

 Roles: Compliance case analyst with sn\_comp\_case.compliance\_case\_analyst role

</td></tr><tr><td>

Notify Assignment Group - Action Task

</td><td>

Informs the members of an assignment group that an action task has been assigned to their group, with its due date.

</td><td>

Sent when a record is inserted or updated.Condition: Assignment group is set or changed and Assigned to is empty.

</td><td>

Recipient: assignment\_group

 Roles: Compliance case business user with sn\_comp\_case.compliance\_case\_business\_user role

</td></tr></tbody>
</table>-   **Public form notifications**

    Sent to verify the email address of a requester who submits a public form.

<table id="table_public_form_notifications_ccm"><thead><tr><th>

Notification

</th><th>

Purpose

</th><th>

Triggering conditions

</th><th>

Recipient and roles

</th></tr></thead><tbody><tr><td>

Public form email send otp code

</td><td>

Sends the requester a one-time verification code to confirm their email address.

</td><td>

Sent when an email verification event is fired for a public form.

</td><td>

Recipient: email

 Roles: None. The recipient is the requester who enters their email address on the public form.

</td></tr></tbody>
</table>
**Parent Topic:**[Compliance Case Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/reference-data-compliance-case-management.md)

