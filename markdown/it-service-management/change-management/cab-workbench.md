---
title: Change Advisory Board \(CAB\) Workbench
description: The Change Advisory Board \(CAB\) Workbench enables CAB managers to schedule, plan, and manage CAB meetings.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/change-management/cab-workbench.html
release: brazil
product: Change Management
classification: change-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Explore, Change Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Change Advisory Board \(CAB\) Workbench

The Change Advisory Board \(CAB\) Workbench enables CAB managers to schedule, plan, and manage CAB meetings.

CAB meetings are typically intended to review and authorize change requests and review recently implemented changes. A standard agenda with the relevant change request details enables the CAB members to conduct risk and impact analysis before the CAB meeting.

\[Omitted video\] Description: Overview of the CAB workbench

The CAB workbench assists you in managing CAB meetings in the following ways:

-   **Define a schedule for CAB meetings**

    Schedule a recurring series of CAB meetings for CAB members to assess the impact and risk of change requests before the meetings.

-   **Define CAB meeting attendees**

    Define members who attend this CAB meeting series for each occurrence. For example, define the CAB board members or any delegates who can substitute if the CAB manager cannot attend.

-   **Define CAB meeting agenda**

    Define filter criteria that determine which change requests are included in any occurrence of a CAB meeting. If a change request is included in an agenda, the change requester is notified of the CAB meeting in which the change request is discussed. The change requester can attend and present the reasons for the proposed change, and explain the intended outcomes and potential risks of the change.

-   **View change calendar**

    Schedule changes by displaying existing planned changes in a change calendar in daily, weekly, and monthly view. The calendar view also lists maintenance windows and blackout schedules, if any.

-   **Approve or reject a change request**

    Approve or reject a change request based on the decision taken in the CAB meeting.

-   **View and record meeting notes**

    Record meeting notes from a specific CAB meeting and share these notes with other meeting attendees.


For a list of the email notifications that the CAB Workbench sends and when they fire, see [CAB Workbench notification events](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/change-management/cab-notification-events.md).

The CAB Definition \[cab\_definition\] table inherits the domain properties from the Schedule \[cmn\_schedule\] table which has the Domain and Domain path columns. Because the CAB Definition table uses the same Child Schedule and Schedule Entry tables as the Schedule table, domain support is identical. The **domain\_master** attribute derives Domain from a parent record. For more information, see [Domain support for schedules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/domain-support-for-schedules.md) .

-   **[CAB Workbench notification events](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/change-management/cab-notification-events.md)**  
The CAB Workbench sends email notifications to CAB meeting attendees, board members, delegates, and agenda item recipients when specific meeting and agenda events occur.

**Parent Topic:**[Exploring Change Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/change-management/exploring-change-management.md)

