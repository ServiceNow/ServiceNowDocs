---
title: Notify voice and SMS capabilities
description: Notify provides support for SMS and voice channels for communicating internally with team members and externally with customers and contractors.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/notify/notify-voice-SMS-capabilities.html
release: australia
product: Notify
classification: notify
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Exploring Notify, Notify, Manage service capabilities, Extend ServiceNow AI Platform capabilities]
---

# Notify voice and SMS capabilities

Notify provides support for SMS and voice channels for communicating internally with team members and externally with customers and contractors.

## Voice capabilities

Notify supports outbound voice calls for notifications and conference management. For more information, see [Configure Notify with Twilio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/notify/t_ConfigureNotifyWithTwilio.md).

## SMS capabilities

Notify supports the following SMS interactions:

-   Outgoing SMS: Send automated SMS notifications to team members, customers, and contractors based on the workflow triggers or subscriptions.
-   Incoming SMS: Receive or route inbound SMS messages to the appropriate workflow or record.

For more information about configuring SMS channels, see [Configure SMS opt-out preferences](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/notify/opt-out-requests.md).

## Outgoing SMS channels

Notify enables applications to send outgoing SMS messages to team members, customers, and contractors. To configure outgoing SMS channels, you must set up an SMS provider \(such as Twilio or Bandwidth\) and configure the corresponding Notify driver in your instance. For more information about configuring SMS channels, see [Configure SMS opt-out preferences](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/notify/opt-out-requests.md).

Notify provides a way for applications to start and manage a conference, send/receive SMS, send/receive calls and present them with an interactive voice response \(IVR\)-like system.

-   **[How Notify processes incoming calls](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/notify/c_ProcessingNotifyCalls.md)**  
Notify processes an incoming call by running the workflow for the called number and exchanging actions with the telephony provider.

**Parent Topic:**[Exploring Notify](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/notify/exploring-notify.md)

