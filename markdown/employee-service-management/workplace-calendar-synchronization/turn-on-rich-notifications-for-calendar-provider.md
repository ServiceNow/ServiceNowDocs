---
title: Turn rich notifications on or off for a calendar provider
description: Receive room calendar notification updates from Microsoft Exchange Online as rich notifications.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/workplace-calendar-synchronization/turn-on-rich-notifications-for-calendar-provider.html
release: australia
product: Workplace Calendar Synchronization
classification: workplace-calendar-synchronization
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 2
keywords: [rich notifications, Use rich notifications, calendar provider, Microsoft Exchange Online, reservable sync configuration, room subscriptions]
breadcrumb: [Rich notifications for Microsoft Exchange Online, Configure, Workplace Calendar Synchronization, Workplace Service Delivery, Employee Service Management]
---

# Turn rich notifications on or off for a calendar provider

Receive room calendar notification updates from Microsoft Exchange Online as rich notifications.

## About this task

The setting is on the calendar provider form and applies to all the rooms under that provider. No other setting is required, such as a reservable sync property.

The setting is available only for Microsoft Exchange Online calendar providers. These providers use the **Microsoft Graph** calendar processor.

Employees see no change when the rich notifications are turned on or off. Reservations and reservation emails work as before.

**Note:** Enabling rich notifications require existing subscriptions to be re-created. For a calendar provider with rich notifications turned on, the subscriptions are created as rich subscriptions.

## Before you begin

Role required: admin

Set up the encryption certificate. See [Set up the encryption certificate for rich notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-calendar-synchronization/set-up-encryption-certificate-for-rich-notifications.md).

Create the calendar provider. See [Configure Microsoft Exchange Online calendar provider](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-calendar-synchronization/configure-xsex-calendar-provider-in-normal-mode.md).

## Procedure

1.  Navigate to **All** &gt; **Workplace Calendar Synchronization** &gt; **Configuration** &gt; **Calendar Providers**.

2.  Open the Microsoft Exchange Online calendar provider.

3.  Select the gear settings icon \[Omitted image "gear-icon.png"\] Alt text: Gear settings icon..

4.  Select and move **Use rich notifications** to the Selected column.

5.  Select **Ok**.

6.  On the Providers page, for Exchange Online Provider, select the Use Rich Notifications column and turn on the rich notifications to **true**.

    By default, the Use rich notifications option is set to **false** for a newly created calendar provider.

    \[Omitted image "exchange-online-rich-notification-turn-option-true.png"\] Alt text: Turn on the rich notification option.

7.  To return to the current synchronization, clear the **Use rich notifications** check box.

    \[Omitted image "provider-form-rich-notification.png"\] Alt text: Exchange online provider form showing the Use rich notification check box.

8.  Select **Update**.

    If the provider has active reservable sync configurations, a message states that all related subscriptions must be reactivated, and that all currently active subscriptions will be deactivated.

9.  To continue, confirm the message.

    The setting is saved. All the rooms under the calendar provider use the rich notification when their subscriptions are active again.

    \[Omitted image "reservable-sycn-configurations.png"\] Alt text: Reservable sync configurations showing subscriptions with active rich notification.


## What to do next

Reactivate the reservable sync configurations that were deactivated. The application doesn't reactivate them automatically. See [Activate or deactivate a Reservable sync configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-calendar-synchronization/activate-or-deactivate-a-reservable-sync-configuration.md).

After you reactivate the configurations, the application creates the room subscriptions again. For a provider with rich notifications turned on, the subscriptions are created as rich subscriptions.

**Parent Topic:**[Rich notifications for Microsoft Exchange Online](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-calendar-synchronization/rich-notifications-for-msexchange-online.md)

**Previous topic:**[Set up the encryption certificate for rich notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-calendar-synchronization/set-up-encryption-certificate-for-rich-notifications.md)

**Next topic:**[Analytics and Reporting Solutions for Workplace Calendar Synchronization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-calendar-synchronization/analytics-reporting-calendar-sync.md)

