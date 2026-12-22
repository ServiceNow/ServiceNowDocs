---
title: Cisco Webex Meetings Spoke
description: Manage users of the Cisco Webex Meetings application. Get a list of all users, view user activity, and deactivate user accounts.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/integrate-applications/integration-hub/cisco-webex-meetings-spoke.html
release: australia
product: Integration Hub
classification: integration-hub
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 2
breadcrumb: [Integration Hub spokes, Build integrations, Integration Hub, Workflow Data Fabric]
---

# Cisco Webex Meetings Spoke

Manage users of the Cisco Webex Meetings application. Get a list of all users, view user activity, and deactivate user accounts.

## Request apps on the Store

Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

## Integration Hub subscription

This spoke requires an Integration Hub subscription. For more information, see [Legal schedules - IntegrationHub overview](https://www.servicenow.com/content/dam/servicenow-assets/public/en-us/doc-type/legal/snc-addendum-integrationhub.pdf).

## Spoke version

Cisco Webex Meetings spoke v2.3.3 is the latest version. For version history of the spoke, see [Cisco Webex Meetings spoke release notes](https://www.servicenow.com/docs/r/store-release-notes/store-integrationhub-rn-cisco-webex.html).

## Spoke dependencies

If you’re having trouble installing the app, ensure that these dependent plugins are installed:

-   ServiceNow IntegrationHub Runtime \(com.glide.hub.integration.runtime\)
-   Complex Object \(com.glide.cobject\)
-   ServiceNow Flow Designer - Dynamic Inputs \(com.glide.hub.dynamic\_inputs\)
-   ServiceNow IntegrationHub Action Step - REST \(com.glide.hub.action\_step.rest\)

**Note:** Some of these plugins are licensable features and require an appropriate license if used outside the spoke implementation. For information on licenses, contact your account manager.

## Supported versions

Webex Meetings XML API

## Spoke actions

The Cisco Webex Meetings spoke provides actions to automate Webex tasks when events occur in the ServiceNow AI Platform. Available actions include:

|Category|Action|Description|
|--------|------|-----------|
|Training Management|Look up Trainings Stream|Retrieves details of all scheduled training sessions.|
|Support Session Management|Look up Support Sessions Stream|Retrieves details of the previously hosted support sessions.|

**Note:** This spoke has a Look up User action and Software Asset Management related actions only.

## Webex Meetings account requirements

The Cisco Webex Meetings spoke requires creating a custom app in Cisco DevNet to generate OAuth 2.0 tokens. See [Create a Webex OAuth application in Cisco DevNet](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/integration-hub/setup-webex-meetings-spoke.md).

## Connection and credential alias requirements

Integration Hub uses aliases to manage connection and credential information, and OAuth credentials. Using an alias eliminates the need to configure multiple credentials and connection information profiles when using multiple environments. If the connection or credential information changes, you don't need to update any actions that use the connection.

This spoke uses the Webex alias record to authorize actions. For information about setting up the spoke, see [Set up Cisco Webex Meetings spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/integration-hub/setup-webex-meetings-spoke.md).

