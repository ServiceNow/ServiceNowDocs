---
title: Salesforce Marketing Cloud Spoke
description: The Salesforce Marketing Cloud spoke is built by Bristlecone, Inc. This spoke provides actions to retrieve records from your Salesforce Marketing Cloud data extensions and retrieve and update user information.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/integration-hub/salesforce-marketing-cloud-spoke.html
release: brazil
product: Integration Hub
classification: integration-hub
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 5
breadcrumb: [Integration Hub spokes, Build integrations, Integration Hub, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Salesforce Marketing Cloud Spoke

The Salesforce Marketing Cloud spoke is built by Bristlecone, Inc. This spoke provides actions to retrieve records from your Salesforce Marketing Cloud data extensions and retrieve and update user information.

## Request apps on the Store

Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

## Integration Hub subscription

This spoke requires an Integration Hub subscription. For more information, see [Legal schedules - IntegrationHub overview](https://www.servicenow.com/content/dam/servicenow-assets/public/en-us/doc-type/legal/snc-addendum-integrationhub.pdf).

## Spoke version

Salesforce Marketing Cloud spoke v1.6.4 is the latest version. For version history of the spoke, see [Salesforce Marketing Cloud spoke release notes](https://www.servicenow.com/docs/r/store-release-notes/store-integrationhub-rn-salesforce-marketing-cloud.html).

## Supported versions

This spoke was built for Salesforce Marketing Cloud Corporate Edition.

## Spoke requirements

Admin user with privileges to create new users and roles in Salesforce Marketing Cloud.

## Spoke dependencies

If you’re having trouble installing the app, ensure that these dependent plugins are installed:

-   Complex Object \(com.glide.cobject\)
-   ServiceNow Integration Hub Runtime \(com.glide.hub.integration.runtime\)
-   ServiceNow Integration Hub Action Step - SOAP \(com.glide.hub.action\_step.soap\)
-   ServiceNow Integration Hub Action Template - Data Stream \(com.glide.hub.action\_type.datastream\)

**Note:** Some of these plugins are licensable features and require appropriate licenses, if used outside the spoke implementation.

## Spoke actions

The Salesforce Marketing Cloud spoke provides actions to automate Salesforce Marketing Cloud tasks when events occurs in your ServiceNow instance. Available actions include:

|Category|Action|Description|
|--------|------|-----------|
|Activity Management|Create File Transfer|Creates a file transfer activity in Salesforce Marketing Cloud.|
|Create Query|Creates a query activity in Salesforce Marketing Cloud.|
|Create Script|Creates a script activity in Salesforce Marketing Cloud.|
|Delete File Transfer|Deletes a file transfer activity in Salesforce Marketing Cloud.|
|Delete Filter|Deletes a filter activity in Salesforce Marketing Cloud.|
|Delete Import|Deletes an import activity in Salesforce Marketing Cloud.|
|Delete Query|Deletes a query activity in Salesforce Marketing Cloud.|
|Delete Script|Deletes a script activity using its unique identifier.|
|Look up File Transfers Stream|Retrieves all file transfer activities from Salesforce Marketing Cloud.|
|Look up Filters Stream|Retrieves all filter activities from Salesforce Marketing Cloud.|
|Look up Imports Stream|Retrieves all import activities from Salesforce Marketing Cloud.|
|Look up Queries Stream|Retrieves all query activities from Salesforce Marketing Cloud.|
|Look up Scripts Stream|Retrieves all script activities from Salesforce Marketing Cloud.|
|Update Query|Updates a query activity in Salesforce Marketing Cloud.|
|Update Script|Updates a script activity in Salesforce Marketing Cloud.|
|Campaign Management|Associate Asset to Campaign|Associates an asset or a collection of assets with a campaign.|
|Create Campaign|Creates a campaign in Salesforce Marketing Cloud.|
|Delete Campaign|Deletes a campaign in Salesforce Marketing Cloud.|
|Look up Campaign Asset by ID|Retrieves details of a campaign asset based on the asset ID.|
|Look up Campaign Assets Stream|Retrieves all assets associated with a campaign.|
|Look up Campaign by ID|Retrieves details of a campaign based on the campaign ID.|
|Look up Campaigns Stream|Retrieves all campaigns from Salesforce Marketing Cloud.|
|Update Campaign|Updates a campaign in Salesforce Marketing Cloud.|
|Contact Management|Create Contact|Creates a contact using the contact key and attribute sets provided in the payload.|
|Delete Contact|Deletes a contact using the contact key.|
|Look up Attribute Groups Stream|Retrieves all attribute groups associated with a specified contact data schema.|
|Look up Contact by Contact Key|Retrieves a contact using the contact key and contact type provided in the payload.|
|Look up Contact Key from Email Addresses|Retrieves the contact key for one or more email channel addresses.|
|Update Contact|Updates a contact using the contact key and attribute sets provided in the payload.|
|Data Extension Management|Look up Data Extension Attributes|Retrieves records from data extensions with less than 2500 records.|
|Look up Data Extension Attributes for Bulk Records Stream|Retrieves bulk records from data extensions.|
|Create Record in Data Extension|Creates a record in a data extension in Salesforce Marketing Cloud.|
|Look up Data Extension by ID|Retrieves a data extension from Salesforce Marketing Cloud based on the ID.|
|Look up Data Extension Columns Stream|Retrieves all data extension column details from Salesforce Marketing Cloud.|
|Look up Data Extensions Stream|Retrieves all data extensions from Salesforce Marketing Cloud.|
|List Management|Create List|Creates a list in Salesforce Marketing Cloud.|
|Look up List by ID|Retrieves details of a list based on the list ID.|
|Look up Lists Stream|Retrieves all lists from Salesforce Marketing Cloud.|
|Subscriber Management|Look up Subscribers Stream|Retrieves subscriber details for a list.|
|User Management|Look up Users Stream|Retrieves user properties for your Salesforce Marketing Cloud users based on the specified user properties and associated filters.|
|Update User by User ID|Updates user properties based on the user ID.|
|Webhook Management|Create Subscription for Webhook|Creates a subscription that specifies which event types to receive notifications for and which callback to receive them on. You can create a subscription only for a verified callback, with up to 200 subscriptions per callback. A new subscription can take up to two minutes to become active.|
|Create Webhook|Registers a new callback to receive event notifications.|
|Regenerate Webhook Signature Key|Regenerates the signature key for a callback. Regenerating a signature key deactivates the existing key.|
|SFMC Callback Verification|Verifies a callback so that it can receive notifications.|

## Spoke tables

The Salesforce Marketing Cloud spoke adds the following table:

<table id="table_ajt_dvq_n4b"><thead><tr><th>

Table

</th><th>

Description

</th><th>

Fields

</th></tr></thead><tbody><tr><td>

Configurations

</td><td>

Displays the list of Salesforce Marketing Cloud configurations, such as data extensions.

</td><td>

-   Configuration Type
-   Configuration Value

</td></tr></tbody>
</table>**Note:** This spoke has a Look up User action and Software Asset Management related actions only.

## Connection and credential alias requirements

The Salesforce Marketing Cloud spoke uses a Connection &amp; Credential alias for the connection setup and the user profile that is attached to the SOAP security policies for the credential setup. If you are connecting to multiple Salesforce Marketing Cloud environments, you must use the same credential information in each environment.

For information about setting up the spoke, see [Set up the Salesforce Marketing Cloud spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/setup-salesforce-marketing-cloud.md).

