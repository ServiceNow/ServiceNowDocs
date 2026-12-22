---
title: Email notifications in GRC: Metrics
description: Email notifications are sent by the GRC: Metrics application at different stages of metric data collection, threshold monitoring, and access to confidential records.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/environmental-social-governance/email-notifications-in-grc-metrics.html
release: brazil
topic_type: reference
last_updated: "2026-12-07"
reading_time_minutes: 4
keywords: [email notifications, metric notifications, metric data task notifications, threshold notifications]
breadcrumb: [GRC: Metrics reference, GRC: Metrics, Operational Sustainability Management]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Email notifications in GRC: Metrics

Email notifications are sent by the GRC: Metrics application at different stages of metric data collection, threshold monitoring, and access to confidential records.

## Email notifications

An admin can modify email notifications to change when to send it, who receives it, and what it contains. For more information, see [Create an email notification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_CreateANotification.md).

The following tables describe the notifications, recipients, and the associated conditions provisioned in the GRC: Metrics application.

-   **Metric data task notifications**

    Sent to the user or users of a group assigned to a metric data task, including a task created for a campaign cycle. The emails are sent when the task is assigned and as its due date nears or passes.

<table id="table_task_notifications_metrics"><thead><tr><th>

Notification

</th><th>

Purpose

</th><th>

Triggering conditions

</th><th>

Recipient and roles

</th></tr></thead><tbody><tr><td>

Email Assignee

</td><td>

Informs the assignee that a metric data task has been assigned to them, with the metric description and the instructions for providing the data.

</td><td>

Sent when a record is inserted or updated.Condition: Assigned to or Assignment group is set or changed.

</td><td>

Recipient: The user or group the task is assigned to

 Roles: Data owner with sn\_grc\_metric.user role

</td></tr><tr><td>

Metric data task - SLA warning Parm

</td><td>

Reminds the assignee that the due date for providing the metric data is approaching, and links to the task.

</td><td>

Sent when the task SLA warning point is reached.Condition: The task is not yet closed and is nearing its due date, as defined by the Metric data task SLA. The SLA starts once the interval date of the task is today or earlier and stops when the task is closed.

</td><td>

Recipient: The user the task is assigned to

 Roles: Data owner with sn\_grc\_metric.user role

</td></tr><tr><td>

Metric data task - SLA breached

</td><td>

Informs the assignee that the due date for providing the metric data has passed, and links to the task.

</td><td>

Sent when the task SLA is breached.Condition: The task isn’t closed by its due date. The SLA is the Metric data task SLA.

</td><td>

Recipient: The user the task is assigned to, with their manager copied. If the task is assigned to a group, the manager of the group is copied.

 Roles: Data owner with sn\_grc\_metric.user role

</td></tr></tbody>
</table>-   **Threshold notifications**

    Sent to the enterprise owner when a threshold is exceeded for a metric or a metric definition.

<table id="table_threshold_notifications_metrics"><thead><tr><th>

Notification

</th><th>

Purpose

</th><th>

Triggering conditions

</th><th>

Recipient and roles

</th></tr></thead><tbody><tr><td>

Threshold rating breached

</td><td>

Informs the enterprise owner that a threshold has been exceeded for a metric. The email gives the metric data, the variation from the previous period, and the threshold rating.

</td><td>

Sent by the threshold breach flow.Condition: A threshold breach is detected for the data of a metric.

</td><td>

Recipient: Enterprise owner user or group of the metric definition

 Roles: Metric manager with sn\_grc\_metric.manager role

</td></tr><tr><td>

Threshold rating breached

</td><td>

Informs the enterprise owner that a threshold has been exceeded for a metric definition. The email gives the metric definition data, the variation from the previous period, and the threshold rating.

</td><td>

Sent by the threshold breach flow.Condition: A threshold breach is detected for the data of a metric definition.

</td><td>

Recipient: Enterprise owner user or group of the metric definition

 Roles: Metric manager with sn\_grc\_metric.manager role

</td></tr></tbody>
</table>-   **Metric definition notifications**

    Sent to the enterprise owner when the setup of a calculated metric definition causes a problem.

<table id="table_definition_notifications_metrics"><thead><tr><th>

Notification

</th><th>

Purpose

</th><th>

Triggering conditions

</th><th>

Recipient and roles

</th></tr></thead><tbody><tr><td>

Incorrect Metric Hierarchy email

</td><td>

Informs the enterprise owner that the metric hierarchy of a calculated metric definition makes metric data contribute more than once. The email lists the metrics or metric definitions that cause the issue.

</td><td>

Sent when a record is inserted or updated.Condition: The status of the calculated metric definition changes to Invalid.

</td><td>

Recipient: Enterprise owner user or group of the calculated metric definition

 Roles: Metric manager with sn\_grc\_metric.manager role

</td></tr></tbody>
</table>-   **Confidentiality notifications**

    Sent to users and groups that are given access to a confidential metric or metric definition.

<table id="table_confidentiality_notifications_metrics"><thead><tr><th>

Notification

</th><th>

Purpose

</th><th>

Triggering conditions

</th><th>

Recipient and roles

</th></tr></thead><tbody><tr><td>

Notify metric confidential users

</td><td>

Informs a user or group that a metric is confidential and that they are a listed confidential user or belong to a listed confidential group. The email links to the metric.

</td><td>

Sent when a record is inserted or updated.Condition: A user is added to the confidential users, or a group is added to the confidential groups, of the metric. The system sends one email for each user or group that’s added.

</td><td>

Recipient: The user or group that was added

 Roles: No role is required to receive the email. To open the metric, a user needs the confidential user role \(sn\_grc.confidential\_user\).

</td></tr><tr><td>

Notify MD confidential users

</td><td>

Informs a user or group that a metric definition is confidential and that they are a listed confidential user or belong to a listed confidential group. The email links to the metric definition.

</td><td>

Sent when a record is inserted or updated.Condition: A user is added to the confidential users, or a group is added to the confidential groups, of the metric definition. The system sends one email for each user or group that’s added.

</td><td>

Recipient: The user or group that was added

 Roles: No role is required to receive the email. To open the metric definition, a user needs the confidential user role \(sn\_grc.confidential\_user\).

</td></tr></tbody>
</table>
**Parent Topic:**[GRC: Metrics reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/environmental-social-governance/grc-metrics-reference.md)

