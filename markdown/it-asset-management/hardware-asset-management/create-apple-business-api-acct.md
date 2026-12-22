---
title: Create an Apple Business API account
description: Create an API account in Apple Business and download its private key, so your ServiceNow instance can retrieve warranty and model data.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/hardware-asset-management/create-apple-business-api-acct.html
release: brazil
product: Hardware Asset Management
classification: hardware-asset-management
topic_type: task
last_updated: "2026-12-03"
reading_time_minutes: 1
breadcrumb: [Set up the Apple Business connection, Integrations and advanced configuration, Configure, Hardware Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create an Apple Business API account

Create an API account in Apple Business and download its private key, so your ServiceNow instance can retrieve warranty and model data.

## Before you begin

Role required: administrator in Apple Business

## Procedure

1.  Navigate to **Preferences** &gt; **API** and create an API account for ServiceNow.

    For more details, see the Create an Apple Business API account topic in the [Apple Business User Guide](https://support.apple.com/en-mo/guide/business/welcome/web).

2.  Generate a private key and download it.

    **Important:** Apple provides the key as a `.pem` file and generates it only once. Store the key securely until you convert it to a `.p12` key store and import the key store into your instance. After the import, delete the `.pem` file.

3.  Note the Client ID and the Key ID of the account.

    **Note:** The Client ID starts with `BUSINESSAPI`.

    If the menu names differ in your version of Apple Business, follow [Apple Business User Guide](https://support.apple.com/en-mo/guide/business/welcome/web) for API accounts. You need the same three items: the `.pem` file, the Client ID, and the Key ID.


## What to do next

[Package the Apple Business private key](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/package-apple-business-key.md).

**Parent Topic:**[Set up the Apple Business connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/apple-business-connection-setup.md)

