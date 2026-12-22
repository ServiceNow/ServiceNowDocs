---
title: Send a message to conference call participants
description: Send a brief text or voice message to conference call participants to give them context for the call.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/notify/send-sms-confcall-participants.html
release: australia
product: Notify
classification: notify
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Using Notify for making conference calls, Using Notify, Notify, Manage service capabilities, Extend ServiceNow AI Platform capabilities]
---

# Send a message to conference call participants

Send a brief text or voice message to conference call participants to give them context for the call.

## Before you begin

Role required: notify\_view, or major\_incident\_manager

## About this task

You must configure a telephony provider like Twilio so that you can use one of the Notify numbers to send SMS to the conference call participants.

## Procedure

1.  Navigate to **All** &gt; **Major Incident Management** &gt; **View Workbench**.

2.  In the **Conference** tab, select the type of the call and select **Start Call**.

3.  In the **Include a brief message for participants** field, enter the message that you want to send to the conference call participants and select **Start Call**.

    \[Omitted image "StartCall.png"\] Alt text: Initiating a conference call.

    **Note:** After you select **Start Call** the message text entered is stored as description on the conference call record. If the base system workflow is not modified, then the workflow takes care of sending this message text as SMS to the user. This is applicable if you have configured a telephony provider.


**Parent Topic:**[Using Notify for making conference calls](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/notify/c_NotifyConferenceCalls.md)

