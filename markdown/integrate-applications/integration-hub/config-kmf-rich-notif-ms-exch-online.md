---
title: Configure Key Management Framework for rich notifications in Microsoft Exchange Online spoke
description: Generate a key pair for the rich notification cryptographic module and export the public key as a PEM certificate. The spoke uses these keys to receive and decrypt rich notifications.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/integration-hub/config-kmf-rich-notif-ms-exch-online.html
release: brazil
product: Integration Hub
classification: integration-hub
topic_type: task
last_updated: "2026-12-11"
reading_time_minutes: 1
breadcrumb: [Microsoft Exchange Online Spoke, Integration Hub spokes, Build integrations, Integration Hub, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Configure Key Management Framework for rich notifications in Microsoft Exchange Online spoke

Generate a key pair for the rich notification cryptographic module and export the public key as a PEM certificate. The spoke uses these keys to receive and decrypt rich notifications.

## Before you begin

Role required: sn\_kmf.admin or sn\_kmf.cryptographic\_manager

**Note:** If you don't have one of these roles, ask your security team or KMF admin to complete this task. If KMF roles aren't set up on your instance, see [Assign Key Management Framework roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/assign-kmf-roles.md).

## About this task

Rich notifications are change notifications that include the resource data of the object that changed. The resource data is encrypted. The spoke webhooks use the keys that you generate in this task to decrypt it in the background.

When you create a subscription, list the fields you want in each notification. Use this format: `users/{user_email_or_id}/events?$select={property1},{property2},...,{propertyN}` For example, `users/istanbul@sncplatform.onmicrosoft.com/events?$select=id,subject,start,end,location` in each notification.

## Procedure

1.  Navigate to **All** &gt; **Key Management** &gt; **Cryptographic Modules** &gt; **All**.

2.  Search for the `sn_ex_online_spke.exchange_rich_notification_crypto` record and open it.

3.  In the **Crypto Specifications** tab in the related lists, select the `exchange_rich_notification_key` key alias.

4.  In the Crypto Specification flow, select **Next** until you reach the **Key Creation** section.

5.  Select **Generate Key**.

    A public data encryption key and a private data decryption key are generated. You can view them in the **Module Keys** tab.

6.  In the **Module Keys** tab, select the key alias of the **Public Data Encryption Key** key type.

7.  Select **Export Public Key to Certificate \(.pem\)**.

    A PEM certificate is generated.


## Result

The public key certificate is available for the spoke webhooks to use in the background for rich notifications.

