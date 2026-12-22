---
title: Components installed with Interview Management
description: With activation of the Interview Management plugin, the associated tables and scheduled jobs are installed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/interview-management/installed-with-int-mgmnt.html
release: brazil
product: Interview Management
classification: interview-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Reference, Interview Management, Hiring Experiences, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Components installed with Interview Management

With activation of the Interview Management plugin, the associated tables and scheduled jobs are installed.

## Scheduled jobs installed

|Scheduled job|Description|
|-------------|-----------|
|Notify Recruiter and Hiring manager on alternate days|Send notifications to Recruiter and Hiring manager.|
|Remind share availability|Reminder to share scheduling preferences|
|Sync interview availability preference status|Update future slots available flag of preferences|
|Purge Interview Preference and Availability Request table data|Purge the data in the Interview Preference and Availability Request tables.|

## Tables installed

|Table|Description|
|-----|-----------|
|Availability request \[sn\_ta\_int\_mgmt\_availability\_request\]|Availability request created to share the scheduling preferences.|
|Interview preference \[sn\_ta\_int\_mgmt\_interview\_preference\]|Interview preferences shared by the interviewers and applicant.|
|Preferred slot \[sn\_ta\_int\_mgmt\_preferred\_slot\]|Preferred slots of the user.|
|Slot repeat config \[sn\_ta\_int\_mgmt\_slot\_repeat\_config\]|Slot repeat configuration for recurring slots.|

**Parent Topic:**[Interview Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/interview-management/interview-management-reference.md)

