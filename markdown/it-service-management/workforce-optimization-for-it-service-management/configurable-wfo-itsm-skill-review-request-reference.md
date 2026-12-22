---
title: Skill review request components in Workforce Optimization for ITSM
description: Workforce Optimization for ITSM installs roles and enables notifications when you install the application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/workforce-optimization-for-it-service-management/configurable-wfo-itsm-skill-review-request-reference.html
release: brazil
product: Workforce Optimization for IT Service Management
classification: workforce-optimization-for-it-service-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Skills Management, Workforce Optimization for ITSM, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Skill review request components in Workforce Optimization for ITSM

Workforce Optimization for ITSM installs roles and enables notifications when you install the application.

**Important:** Starting with the Brazil release, Workforce Optimization for ITSM is being prepared for future deprecation. It will be hidden and no longer installed on new instances but will continue to be supported. For details, see the [Deprecation Process \[KB0867184\]](https://support.servicenow.com/kb_view.do?sysparm_article=KB0867184) article in the Now Support Knowledge Base.

## Roles

|Role title \[name\]|Description|
|-------------------|-----------|
|Skill review manager \[sn\_wfo\_skillreview.manager\]|Grants administrative rights to create, read, update, and delete \(CRUD\) skill review request records.|
|Skill review user \[sn\_wfo\_skillreview.user\]|Grants administrative rights to create, read, or update skill review request records.|

## Notifications

Navigate to **All** &gt; **System Notifications** &gt; **Provider** &gt; **Notifications** to access the notifications below that are provided by default. For more information on adding notifications, see [Provider notification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/notification-provider.md)

<table id="table_nhy_chs_35b"><thead><tr><th>

Notification name

</th><th>

Value

</th></tr></thead><tbody><tr><td>

Skill Request Pending Manager Review

</td><td>

When enabled, the manager receives a notification when their agent submits a skill review request to their manager for review.-   **Type:**string
-   **Default value:**true

</td></tr><tr><td>

Skill Request Reviewed

</td><td>

When enabled, the agent receives a notification when their manager submits a skill request that has been reviewed.-   **Type:**string
-   **Default value:**true

</td></tr><tr><td>

Skill Request Cancel

</td><td>

When enabled, if the agent or manager cancels the skill review request then the skill review request assignee will receive a notification.-   **Type:**string
-   **Default value:**true

</td></tr><tr><td>

Skill Request Pending User Review

</td><td>

When enabled, the agent receives a notification that their manager has submitted a skill request for the agent to review.-   **Type:**string
-   **Default value:**true

</td></tr></tbody>
</table>**Parent Topic:**[Skills Management in Workforce Optimization for ITSM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/workforce-optimization-for-it-service-management/skills-management-wfo-itsm.md)

