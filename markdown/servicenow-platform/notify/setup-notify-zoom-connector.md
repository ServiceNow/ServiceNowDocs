---
title: Set up Notify Zoom connector in Zoom
description: Use the Notify Zoom connector to manage and start Zoom meetings from any task record, such as an incident or change.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/notify/setup-notify-zoom-connector.html
release: australia
product: Notify
classification: notify
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Configure Notify Zoom connector in Notify, Configuring Notify, Notify, Manage service capabilities, Extend ServiceNow AI Platform capabilities]
---

# Set up Notify Zoom connector in Zoom

Use the Notify Zoom connector to manage and start Zoom meetings from any task record, such as an incident or change.

## Before you begin

Role required: notify\_setup\_admin, Zoom admin

1.  The Zoom spoke must be installed on your instance.
2.  The required credentials and connections to Zoom must be set up on your instance.
3.  The Notify Zoom connector must be configured with the same Zoom account with which you created the OAuth app for Zoom spoke.

## Procedure

1.  On your Zoom OAuth app, navigate to **Feature** &gt; **Add Feature** &gt; **Event Subscription**.

2.  Use the toggle button to enable the event subscription feature.

3.  In the form that appears, fill in the URL using the following URL format: `https://yourinstancename.com/api/sn_notify_zoom/notify_zoom/ZoomEvent`

    The URL is used to post information about events in Zoom to your instance.

4.  Use the **Add Events** button to list all the events which Zoom is informing Notify about.

5.  In the categories that appear, select **Meeting** and select all the meeting-related events from the list and select **Done.**

6.  Under **Recording**, select **All Recordings have completed** and **Recording Transcript files have completed** from the list and select **Done**.

7.  Select **Save** on the Add feature screen.

    A **Verification Token** appears on the Add Feature screen.

8.  Record the token by selecting **Copy**.


## What to do next

Configure Notify with the verification token from Zoom.

**Parent Topic:**[Configure Notify Zoom connector in Notify](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/notify/configure-notify-zoom-connector.md)

**Related topics**  


[Configure Notify Zoom connector in Notify](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/notify/configure-notify-zoom-connector.md)

