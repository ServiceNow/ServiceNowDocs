---
title: Privacy Management email notifications
description: Reminders enable relevant users to perform their assessments and complete the tasks associated with them.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/privacy-workspace/privacy-management-email-notifications.html
release: brazil
product: Privacy Workspace
classification: privacy-workspace
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Reference, Privacy Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Privacy Management email notifications

Reminders enable relevant users to perform their assessments and complete the tasks associated with them.

By default, the Privacy Management application includes the following types of email notifications.

-   Email notifications to the entity owner for privacy screening assessment.
-   Email notifications to the entity owner for privacy impact assessment.
-   Email notification received for Entity owner for when Privacy Assessment is cancelled when Assessment is in Open state.
-   Email notification received for Entity owner for when Privacy Assessment is cancelled when Assessment is in Work-in-progress state.

The following table describes the recipient list of notifications and the associated conditions when a notification is sent.

|Notification|Condition|Recipients|
|------------|---------|----------|
|Privacy assessment notification: New assessment on Privacy Screening Assessment|When a new privacy screening assessment is initiated.|Entity owner|
|Email notification sent to the entity owner for Privacy Impact Assessment.|When an entity owner receives a Privacy Impact Assessment.|Privacy manager|
|Email notification sent to the entity owner when Privacy Assessment is canceled when the assessment is in **Open state**.|When a privacy assessment is canceled and the assessment is in **Ready to take** state.|Entity owner|
|Email notification sent to the entity owner when Privacy Assessment is canceled when Assessment is in **Work In progress** state.|When a privacy assessment is canceled and the assessment is in **Work in progress** state.|Entity owner|
|Remainder email notification sent to the entity owner when the Privacy Assessment is in the due date.|Reminder email for when the assessment is due.|Entity owner|
|Overdue email notification sent to the entity owner when Privacy Assessment is overdue.|Overdue email|Entity owner|

**Parent Topic:**[Privacy Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/privacy-mgmt-reference.md)

