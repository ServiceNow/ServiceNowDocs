---
title: Configure advanced SMS settings
description: Use Twilio co-pilot features to improve SMS delivery, such as sending high volumes from multiple numbers or reaching large user lists in one API request.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/notify/t\_ConfigureNotifyforVoiceandSMS.html
release: australia
product: Notify
classification: notify
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Configure Notify with Twilio, Configuring Notify, Notify, Manage service capabilities, Extend ServiceNow AI Platform capabilities]
---

# Configure advanced SMS settings

Use Twilio co-pilot features to improve SMS delivery, such as sending high volumes from multiple numbers or reaching large user lists in one API request.

## Before you begin

Role required: notify\_admin

## About this task

The Twilio co-pilot features are enabled in your instance after they are configured. An example of a copilot feature is that you can configure which identity \(phone number, shortcode, or alpha sender ID\) to use to send a message. You can also spread the messaging traffic over several phone numbers or prioritize an alpha sender ID when sending messages to countries where alpha senders are commonly used. To know more about these features, see [https://www.twilio.com/copilot](https://www.twilio.com/copilot).

**Important:** All the Twilio numbers must be part of the same messaging service for which you have enabled the **Advance SMS Features** feature.

The Twilio Notify bulk SMS feature is used to send SMS in bulk to customers. Use the passthrough sendBulkSMS API to reach many users by using a single API request. For more information on these features visit [https://www.twilio.com/notify](https://www.twilio.com/notify)

## Procedure

1.  Navigate to **All** &gt; **Notify** &gt; **Administration** &gt; **Twilio Direct Configuration**.

2.  On the Twilio Account Properties page, enter your **Account SID**.

3.  Enter your **Auth Token**.

4.  Select **Connect**.

5.  On the **Advance SMS Features** tab, select the **Intelligent SMS Handling** check box.

    **Note:** To set up Alpha Sender ID, users need to go to Twilio console.

    When you enable **Intelligent SMS Handling**, the "Messaging Service SID" is used to send the SMS even if a Twilio number is used in Notify.sendSMS API.

6.  On the **Advance SMS Features** tab, select the **Twilio Notify Bulk SMS** check box.

    **Note:** This feature uses Twilio Notify feature and might have an associated cost. Contact Twilio Support for more details.


**Parent Topic:**[Configure Notify with Twilio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/notify/t_ConfigureNotifyWithTwilio.md)

**Related topics**  


[Using Notify with SMS](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/notify/c_NotifySMS.md)

