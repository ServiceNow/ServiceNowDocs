---
title: Create push message content
description: Create a record to determine what information the notification displays to your users.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/mobile/actionable-push-notification-5.html
release: brazil
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 1
breadcrumb: [Configure actionable push notifications, Push notifications, Before implementation, Configuration detail, Configuring the Mobile Platform, Mobile Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Create push message content

Create a record to determine what information the notification displays to your users.

## Before you begin

Role required: admin

## Procedure

1.  In your push notification record, click **Create Push Message Content** in the **Related Links** section.

    If you're not already in this record, Navigate to **System Mobile** &gt; **Mobile Push Notifications** &gt; **Push Notifications**, and open the notification you created in previous steps.

2.  In the **Push Notification Message Content** form, fill in the fields.

<table id="table_kky_4cb_zlb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of your push message content record. This name is not visible to your users.

</td></tr><tr><td>

Application

</td><td>

Scoped application associated with this record. This is automatically filled in with the current application.

</td></tr><tr><td>

Push app

</td><td>

Mobile app that uses your push notification.

</td></tr><tr><td>

Push Message Generation

</td><td>

Script that generates the push notification. When you create message content using these steps, this script is automatically generated.**Note:** The system handles some keys in a special way. Using these keys can change or remove content without showing any warning. Avoid using them as custom keys unless you want the behavior described.

-   **iOS**
    -   Key: `apps` Reserved by ServiceNow. Merged into the APNs `aps` section. If omitted, built from the message and subject.
    -   Key: `aps.alert` A dictionary is merged with the title and body, and your values take preference. A string is used as is, and the title and body are dropped.
    -   Key: `sncAppleKeys` Reserved by ServiceNow. Its `aps` and `custom` entries are merged and the key is never sent to the device.
-   **Android**
    -   Key: `message` Set to the notification message if you don't supply one.
    -   Key: userSysId. Added by the system. A custom key with the same name is overwritten.
    -   Key: `sncGoogleKeys` Reserved by ServiceNow. Read but never sent. Holds the FCM options such as`timeToLive`, `collapseKey`, and `priority`.


</td></tr></tbody>
</table>3.  Select **Submit**.


**Parent Topic:**[Configure actionable push notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/mobile/actionable-push-notification.md)

