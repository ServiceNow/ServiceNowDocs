---
title: Setting up SMS and voice messaging as contact methods
description: To send On-call escalation notifications as SMS or voice messages, you must configure Notify.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/on-call-scheduling/c\_UseNotifyWithOnCallScheduling.html
release: brazil
product: On-Call Scheduling
classification: on-call-scheduling
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configuring On-Call Scheduling, On-Call Scheduling, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Setting up SMS and voice messaging as contact methods

To send On-call escalation notifications as SMS or voice messages, you must configure Notify.

Configure the following items to use Notify with On-Call Scheduling:

-   You must add at least one Notify phone number to the On-Call Group number group. This group is configured by default to handle inbound SMS responses \(via On-Call: Check Assignment Response\) that accepts or rejects an on-call assignment and to handle outbound voice calls \(via On-Call: Assign by Acknowledgement Voice\) to accept or reject assignments.
-   You must configure workflows, such as the On-Call: Assign by Acknowledgement to drive escalations via SMS and Voice.

To set up SMS and voice message as contact methods, see [Set up Notify with On-Call Scheduling](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/t_SetUpNotifyWithOnCall.md)

**Parent Topic:**[Configuring On-Call Scheduling](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/on-call-scheduling/configuration.md)

**Related topics**  


[On-Call Assign by Acknowledgement workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/c_OnCallAssignByAckWorkflow.md)

[Controlling the on-call communication channel with Notify](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/c_OnCallNotifyForceCommChannel.md)

