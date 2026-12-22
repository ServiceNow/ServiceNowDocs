---
title: Approval Configuration form
description: Field descriptions for the Approval Configuration form in Advanced Approval Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/approval-configuration-form.html
release: brazil
topic_type: reference
last_updated: "2026-11-13"
reading_time_minutes: 1
breadcrumb: [Advanced Approval Management reference, Configure, price, quote, Reference, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Approval Configuration form

Field descriptions for the Approval Configuration form in Advanced Approval Management.

**Note:** To edit an approval configuration, you need the sn\_adv\_appr\_mgmt.approval\_rule\_writer role, and your application scope must be set to Advanced Approval Management.

<table id="table_iqj_lrv_43c"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the configuration for a Sales Customer Relationship Management entity, for example Quote.

</td></tr><tr><td>

Entity table

</td><td>

Sales Customer Relationship Management Entity for the approval configuration. For example, if you're creating an approval configuration for Quote Management, select the Quote \[sn\_quote\_mgmt\_core\_quote\] table.

</td></tr><tr><td>

Allow escalations

</td><td>

Option that turns on escalations for approvals. If you select this option, you must also define escalation details in the appropriate approval rules, including the escalation assignee, length of time allowed for approval completion, and associated Service Level Agreement \(SLA\). For information on the escalation details defined in an approval rule, see [Create Approval Rule form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-approval-rule-form.md).

</td></tr><tr><td>

Allow email consolidation

</td><td>

Option that turns on the consolidation of multiple approval email requests for an approver or approval group into a single email.

</td></tr><tr><td>

Send auto reminders

</td><td>

Option that enables notification approval reminders to be sent automatically to approvers.

</td></tr><tr><td>

Reminder schedule

</td><td>

Option displayed when **Send auto reminders** is enabled. Enter the time \(days, hours, minutes, seconds\) at which approval reminder notifications are sent.

</td></tr></tbody>
</table>**Parent Topic:**[Advanced Approval Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/advanced-approval-management-reference.md)

**Related topics**  


[Create an approval configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-approval-configuration.md)

