---
title: Set up the encryption certificate for rich notifications
description: Generate the encryption keys that the Microsoft Exchange Online spoke uses to read encrypted rich notifications, and export the public key as a certificate.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/workplace-calendar-synchronization/set-up-encryption-certificate-for-rich-notifications.html
release: australia
product: Workplace Calendar Synchronization
classification: workplace-calendar-synchronization
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 2
keywords: [encryption certificate, rich notifications, Key Management Framework, KMF, cryptographic module, public key, PEM certificate, Microsoft Exchange Online]
breadcrumb: [Rich notifications for Microsoft Exchange Online, Configure, Workplace Calendar Synchronization, Workplace Service Delivery, Employee Service Management]
---

# Set up the encryption certificate for rich notifications

Generate the encryption keys that the Microsoft Exchange Online spoke uses to read encrypted rich notifications, and export the public key as a certificate.

## About this task

Microsoft encrypts the event details in a rich notification with a public key. The Key Management Framework \(KMF\) on your instance holds the key pair. The crypto module and its crypto specification for the Microsoft Exchange Online spoke are installed with the application. You generate the keys and export the public key as a certificate. The application then sends the certificate to Microsoft when it creates the room subscriptions, and the spoke uses the private key to decrypt the notifications.

The keys are different on every instance, because the same keys can't be shared across instances. Complete this task on each instance where you want to use rich notifications.

**Important:** The private key stays in the KMF. You can't export it.

## Before you begin

Make sure that you have provided the **sn\_kmf.admin** role to the user who configures and sets up the rich notification.

**Note:** Reach out to your Security or KMF team \(users with role **sn\_kmf.admin** or **sn\_kmf.cryptographic\_manager**\) for providing the **sn\_kmf.admin** role.

Role required: sn\_kmf.admin

## Procedure

1.  Navigate to **All** &gt; **Key Management** &gt; **Cryptographic Modules** &gt; **All**.

    The Cryptographic Modules page opens.

2.  In the Name column, search for "Exchange online" or "online".

3.  Select **sn\_ex\_online\_spoke.exchange\_rich\_notification** cryptographic module to open it.

    \[Omitted image "exchange-cryptographic-module-form.png"\] Alt text: Cryptographic Module form to select crypto specifications.

4.  From Related list, select the **Crypto Specifications** tab and select to open it.

5.  Select **Generate Key** to generate a public and private key.

    You're required to do this only for the first time you're configuring rich notification.

    \[Omitted image "generate-key-option.png"\] Alt text: Generate a public and private key for encryption.

6.  In the Related list, select the **Module Keys** tab.

7.  Select the generated public key.

    \[Omitted image "public-private-crypto-key.png"\] Alt text: Select the public key to export it.

8.  The Lifecycle \(exchange\_rich\_notification\_key\) page opens.

9.  Select **Export public key to certificate\(.pem\)** version.

    \[Omitted image "export-public-key-to-certificate.png"\] Alt text: Export the public key to PEM certificate.

    The application creates a PEM certificate from the public key which is used for subscription.

    The certificate is available to the application. When rich notifications are turned on for the calendar provider, the application sends the certificate to Microsoft automatically as part of each room subscription. You don't have to subscribe to the rooms manually.


## What to do next

Turn on rich notifications for your calendar provider. For more information, see [Turn rich notifications on or off for a calendar provider](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-calendar-synchronization/turn-on-rich-notifications-for-calendar-provider.md).

**Parent Topic:**[Rich notifications for Microsoft Exchange Online](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-calendar-synchronization/rich-notifications-for-msexchange-online.md)

**Previous topic:**[Rich notifications for Microsoft Exchange Online](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-calendar-synchronization/rich-notifications-for-msexchange-online.md)

**Next topic:**[Turn rich notifications on or off for a calendar provider](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-calendar-synchronization/turn-on-rich-notifications-for-calendar-provider.md)

**Related topics**  


[Turn rich notifications on or off for a calendar provider](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/workplace-calendar-synchronization/turn-on-rich-notifications-for-calendar-provider.md)

