---
title: Apple Business Spoke
description: Get the warranty details and model numbers of your Apple hardware assets from the Apple Business application.Also reuse this short description in the release notes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/integrate-applications/integration-hub/apple-business-spoke.html
release: australia
product: Integration Hub
classification: integration-hub
topic_type: concept
last_updated: "2026-12-10"
reading_time_minutes: 2
breadcrumb: [Integration Hub spokes, Build integrations, Integration Hub, Workflow Data Fabric]
---

# Apple Business Spoke

Get the warranty details and model numbers of your Apple hardware assets from the Apple Business application.

## Request apps on the Store

Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

## Integration Hub subscription

This spoke requires an Integration Hub subscription. For more information, see [Legal schedules - IntegrationHub overview](https://www.servicenow.com/content/dam/servicenow-assets/public/en-us/doc-type/legal/snc-addendum-integrationhub.pdf).

## Spoke version

Apple Business Spoke v1.0.0 is the latest version.

## Supported versions

This spoke was built for Apple Business v1, but may be compatible with later versions.

## Spoke requirements

-   An Apple Business account with the administrator role, and an API account that provides a private key \(`.p8` file\), a Client ID, and a Key ID. For more details, see the Create an Apple Business API account topic in the [Apple Business User Guide](https://support.apple.com/en-mo/guide/business/welcome/web).
-   A user with both the admin and sn\_kmf.cryptographic\_manager roles to import the key into Key Management Framework.

## Spoke dependencies

If you’re having trouble installing the app, check if dependent plugin, ServiceNow IntegrationHub Action Step - REST \[com.glide.hub.action\_step.rest\] is installed.

**Note:** Some of the plugins are licensable features and require appropriate licenses, if used outside the spoke implementation.

## Spoke actions

The Apple Business Spoke provides actions that call Apple Business API to fetch asset warranty and model number. Available actions include:

|Category|Action|Description|
|--------|------|-----------|
|Device Management|Look up device|Fetches device details for a serial number if the device is enrolled in your Apple Business account.|
|Look up AppleCare coverage|Fetches current and past warranties for a serial number.|

**Note:** For more information about integrating Hardware Asset Management with Apple Business to get asset warranty and model number details, see [Apple Business integration for Hardware Asset Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/it-asset-management/ham-with-apple-business.md).

## Connection and credential alias requirements

Integration Hub uses aliases to manage connection and credential information, and OAuth credentials. Using an alias eliminates the need to configure multiple credentials and connection information profiles when using multiple environments. If the connection or credential information changes, you don't need to update any actions that use the connection.



