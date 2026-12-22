---
title: ServiceNow University Spoke
description: Manage the courses on the ServiceNow University platform from your ServiceNow instance. For example, get the details of all the courses on ServiceNow University by executing a spoke action from your ServiceNow instance.Also reuse this short description in the release notes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/integration-hub/now-learning-spoke.html
release: brazil
product: Integration Hub
classification: integration-hub
topic_type: concept
last_updated: "2026-09-02"
reading_time_minutes: 1
breadcrumb: [Integration Hub spokes, Build integrations, Integration Hub, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# ServiceNow University Spoke

Manage the courses on the ServiceNow University platform from your ServiceNow instance. For example, get the details of all the courses on ServiceNow University by executing a spoke action from your ServiceNow instance.

## Request apps on the Store

Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

## ServiceNow University spoke subscription

The ServiceNow University spoke is available with the ITSM Enterprise license. You can integrate Coaching with Learning with ServiceNow University. For more information, see [External Content Integration Sources](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/integration-source-coaching-with-learning-coaching-wfo-itsm.md).

## Spoke version

ServiceNow University Spoke v1.1.1 is the latest version. For version history of the spoke, see [ServiceNow University Spoke release notes](https://www.servicenow.com/docs/r/store-release-notes/store-rn-itsm-now-learning-spoke.html).

## Spoke actions

The ServiceNow University spoke provides actions to automate ServiceNow University tasks when events occurs in your ServiceNow instance. Available actions include:

|Action|Description|
|------|-----------|
|Look up Courses Stream|Provides course details.|
|Look up User Courses Activity Stream|Provides course activity for all users for a specific time period.|

## Connection and credential alias requirements

Integration Hub uses aliases to manage connection and credential information, and OAuth credentials. Using an alias eliminates the need to configure multiple credentials and connection information profiles when using multiple environments. If the connection or credential information changes, you don't need to update any actions that use the connection.

