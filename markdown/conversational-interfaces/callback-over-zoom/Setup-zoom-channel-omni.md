---
title: Configure the Zoom channel for callbacks over Zoom
description: Allow agents to call users back over Zoom by enabling the Zoom callback channel and specifying the host email address.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/conversational-interfaces/callback-over-zoom/Setup-zoom-channel-omni.html
release: zurich
product: Callback over Zoom
classification: callback-over-zoom
topic_type: task
last_updated: "2025-07-31"
reading_time_minutes: 1
breadcrumb: [Setting up Zoom extension for Omnichannel Callback, Zoom extension for Omnichannel Callback, Manage people and work, Conversational Interfaces]
category: translation-type:source
---

# Configure the Zoom channel for callbacks over Zoom

Allow agents to call users back over Zoom by enabling the Zoom callback channel and specifying the host email address.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All**, and then enter `sys_cs_channel.list` in the navigation filter.

2.  On the Messaging Channels form, select the **Zoom** channel.

3.  If you are prompted in a message at the top of the form to switch applications to be able to edit the record, select the word **here**.

4.  In the Channel Properties section, configure the channel properties.

    -   Set the **enabled** property to true.

    -   In the **host\_email** property, enter the email with which the meetings should be created.

5.  Select **Update**.


