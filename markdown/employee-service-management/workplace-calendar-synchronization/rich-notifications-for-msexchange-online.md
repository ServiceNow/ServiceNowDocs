---
title: Rich notifications for Microsoft Exchange Online
description: Receive room calendar changes from Microsoft Exchange Online as rich notifications, so that reservations reach the Confirmed state sooner.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/workplace-calendar-synchronization/rich-notifications-for-msexchange-online.html
release: australia
product: Workplace Calendar Synchronization
classification: workplace-calendar-synchronization
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 2
keywords: [rich notifications, Microsoft Exchange Online, calendar synchronization, encrypted event details, Microsoft Graph, calendar provider, reservable sync configuration]
breadcrumb: [Configure, Workplace Calendar Synchronization, Workplace Service Delivery, Employee Service Management]
---

# Rich notifications for Microsoft Exchange Online

Receive room calendar changes from Microsoft Exchange Online as rich notifications, so that reservations reach the Confirmed state sooner.

Existing calendar providers continue to use the current standard sync until they turn on the rich notifications. By default, Microsoft Exchange Online sends only the ID of a changed calendar event. The Workplace Calendar Synchronization application then makes an extra call to Microsoft Exchange Online to fetch the event details. With rich notifications, Microsoft Exchange Online includes the event details in the notification itself, in an encrypted form.

## How rich notifications work

Employees see their reservations confirmed sooner, because event details arrive with the notification.

**Note:** Rich notifications apply to Microsoft Exchange Online calendar providers that use the Microsoft Graph calendar processor. They don't apply to Google Calendar or Microsoft Exchange On-Premises.

-   Rich notifications are optional and is available only with Microsoft Exchange Online. Administrators can keep synchronizing without the rich notifications.
-   You turn them on for each calendar provider by activating the **Use rich notifications** field option.

    The Workplace Reservation Management application receives room calendar changes from Microsoft Exchange Online as rich notifications. Microsoft includes the encrypted event details in the notification, and the extra calls to fetch additional details are no longer needed.

-   The fields that Microsoft Exchange Online sends in a rich notification are predefined by the application. You don't configure them.
-   When you turn the setting on or off for a calendar provider that has active reservable sync configurations, all of those configurations are deactivated. You reactivate them after the change.

Microsoft Exchange Online encrypts the event details and application needs a key pair to read them. See [Set up the encryption certificate for rich notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-calendar-synchronization/set-up-encryption-certificate-for-rich-notifications.md).

## Deactivating a reservable sync configuration

When you deactivate a reservable sync configuration, its subscription is deleted immediately, both in Microsoft Exchange Online and in the application. If more than one application uses the same subscription, only this application is removed from the subscription.

1.  [Set up the encryption certificate for rich notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-calendar-synchronization/set-up-encryption-certificate-for-rich-notifications.md)  
Generate the encryption keys that the Microsoft Exchange Online spoke uses to read encrypted rich notifications, and export the public key as a certificate.
2.  [Turn rich notifications on or off for a calendar provider](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-calendar-synchronization/turn-on-rich-notifications-for-calendar-provider.md)  
Receive room calendar notification updates from Microsoft Exchange Online as rich notifications.

**Parent Topic:**[Configure Workplace Calendar Synchronization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-calendar-synchronization/configure-rsv-sync.md)

**Related topics**  


[Install Workplace Calendar Synchronization]()

