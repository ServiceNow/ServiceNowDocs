---
title: Capturing information from a user in a WhatsApp chat conversation
description: Use the collection of input controls provided by the Assistant Designer to prompt and capture information from a requester in a WhatsApp chat conversation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/conversational-interfaces/virtual-agent/messg-whatsapp-capture-info.html
release: brazil
product: Virtual Agent
classification: virtual-agent
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Using, WhatsApp \(powered by Twilio\), Integrate VA with messaging apps, Conversational Integration apps for Virtual Agent, Conversational Interfaces]
category: translation-type:source
solution_area: Platform
solution_area_id: SOLU014
---

# Capturing information from a user in a WhatsApp chat conversation

Use the collection of input controls provided by the Assistant Designer to prompt and capture information from a requester in a WhatsApp chat conversation.

The Assistant Designer Asset library contains a diagram tool for creating and managing topics, which are blueprints for conversations between a virtual agent and user. For more information, see [Build conversations in the Asset library in Assistant Designer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/virtual-agent/conversation-designer-virtual-agent.md).

## User notification consent

Users must opt in to receive notifications. No notifications can be delivered until the user grants consent.

There are two ways for users to grant consent to receive notifications:

-   The user can enter `Notification` into the WhatsApp chat with your business. The user gets a bot response with the option to subscribe or unsubscribe from receiving notifications for your business on WhatsApp.
-   As the administrator, you can set up the option for users to subscribe or unsubscribe from notifications from your portal. See [Subscription-based notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/c_SubscriptionBasedNotifications.md) for more information.

## User input controls

The Conversational Integration with WhatsApp \(powered by Twilio\) application supports the following user input controls in Assistant Designer.

|User input control|Description|
|------------------|-----------|
|Text|User enters a plain text string in the conversation.|
|Static Choice|User selects an item from a predefined list.|
|Boolean|User enters a Boolean response to the bot. For example, the user can reply `Yes` or `No` in a chat conversation.|
|File Picker|User sends a file to the bot.|
|Date Time|User selects a calendar date, time \(hours and minutes\), or both.|
|Carousel|User selects a single item from the carousel.|

For more information about configuring user input controls, see [Assistant Designer user input controls](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/virtual-agent/va-user-inputs.md).

The Conversational Integration with WhatsApp \(powered by Twilio\) application supports the following bot responses in Assistant Designer.

|Bot response|Description|
|------------|-----------|
|Text|Bot sends a plain text string to the user.|
|Image|Bot sends an image to the user.|
|Link|Bot sends a web link to the user.|
|Web UI image card output|Bot sends content from a record in a compact format, including an image with text.|
|Table|Bot response is displayed as a table.|

For more information about configuring bot responses, see [Assistant Designer bot responses](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/virtual-agent/va-bot-responses.md).

**Parent Topic:**[Using Conversational Integration with WhatsApp \(powered by Twilio\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/virtual-agent/messg-whatsapp-using.md)

