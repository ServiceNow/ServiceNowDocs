---
title: CAB Workbench notification events
description: The CAB Workbench sends email notifications to CAB meeting attendees, board members, delegates, and agenda item recipients when specific meeting and agenda events occur.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/change-management/cab-notification-events.html
release: brazil
product: Change Management
classification: change-management
topic_type: reference
last_updated: "2026-12-09"
reading_time_minutes: 2
breadcrumb: [Change Advisory Board \(CAB\) Workbench, Explore, Change Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# CAB Workbench notification events

The CAB Workbench sends email notifications to CAB meeting attendees, board members, delegates, and agenda item recipients when specific meeting and agenda events occur.

## CAB notifications

The following table lists each CAB notification, the table it runs on, the event that triggers it, when the event fires, and who receives the notification.

|Notification|Table|Event|Fires when|Recipients|
|------------|-----|-----|----------|----------|
|CAB Attendee meeting invitation|`cab_attendee`|`sn_change_cab.meeting.attendee.invite`|A user sends meeting invitations by using one of the invitation actions. This event applies to attendees with the CAB manager or attendee reason.|The attendee on the CAB attendee record|
|CAB board member meeting invitation|`cab_attendee`|`sn_change_cab.meeting.cab_board.invite`|A user sends meeting invitations by using one of the invitation actions. This event applies to CAB board attendees who aren't delegates.|The CAB board attendee|
|CAB delegate meeting invitation|`cab_attendee`|`sn_change_cab.meeting.delegate.invite`|A user sends meeting invitations by using one of the invitation actions. This event applies to CAB board attendees who are listed as delegates for the meeting.|The delegate attendee|
|CAB Attendee meeting cancellation|`cab_attendee`|`sn_change_cab.meeting.cancel.notify`|The state of the CAB meeting changes to Canceled.|Attendees who were sent a meeting invitation and haven't declined it|
|CAB Meeting Delegate added|`cab_attendee`|`sn_change_cab.meeting.attendees.delegate`|A CAB board attendee who is also listed as a delegate for the meeting is added or updated on the meeting.|The delegate attendee|
|CAB Change Request Delegate added|`cab_agenda_item`|`sn_change_cab.change_request.delegate`|The CAB delegate on a change request changes while the change request is a pending agenda item in a CAB meeting.|The new delegate|
|ShareMeetingNotes|`cab_meeting`|`sn_change_cab.shareMeetingNotes`|A user selects **Share Notes** to share the meeting notes.|The meeting attendees|
|CAB Agenda item about to be discussed|`cab_agenda_item`|None. The notification is condition-based.|When an agenda item moves to the In Progress state, the next pending agenda items are flagged for notification. The number of flagged items equals the value of the **notification\_lead\_time** field. The notification is sent when the **notification\_sent** field on an agenda item changes to true.|The users in the **notification\_recipients** field on the agenda item|

## Actions that send CAB meeting invitations

The CAB Attendee, CAB board member, and CAB delegate meeting invitations are sent when a user selects one of the following actions on a CAB meeting:

-   **Send meeting request to attendees**, which is available only while the CAB meeting is in the Pending or In Progress state
-   **Notify all attendees**
-   **Notify new attendees**, which sends invitations only to attendees who haven't received one yet
-   **Refresh agenda items \(with emails\)**

Start and end times are required on a CAB meeting, so invitations always include them. When you resend an invitation, the attendee's existing calendar entry is updated instead of a new entry being created.

For more information, see [Send CAB meeting request to attendees](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/change-management/send-cab-meeting-request-attendees.md).

**Parent Topic:**[Change Advisory Board \(CAB\) Workbench](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/change-management/cab-workbench.md)

