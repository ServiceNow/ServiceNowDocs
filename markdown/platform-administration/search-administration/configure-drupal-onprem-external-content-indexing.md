---
title: Configure Drupal on-premise for external content indexing
description: Create and authorize an OAuth 2.0 application in the Drupal on-premise to allow the Drupal external content connector to access your Drupal on-premise source system.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/platform-administration/search-administration/configure-drupal-onprem-external-content-indexing.html
release: australia
product: Search Administration
classification: search-administration
topic_type: task
last_updated: "2026-08-10"
reading_time_minutes: 1
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Drupal on-premise external content connector, Configure, External Content Connectors, Search administration, Configure core features, Administer the ServiceNow AI Platform]
---

# Configure Drupal on-premise for external content indexing

Create and authorize an OAuth 2.0 application in the Drupal on-premise  to allow the Drupal external content connector to access your Drupal on-premise source system.

## Before you begin

You need  privileges for the Drupal on-premise .

Role required: none

## About this task

The Drupal on-premise external content connector retrieves basic pages and articles from  in your Drupal on-premise source system using the  API.

To allow the connector to access your Drupal on-premise source system via the  API, you must configure and authorize an OAuth 2.0 application in the Drupal on-premise . Your connector admin can use settings copied from the OAuth 2.0 application and its  to configure the Drupal on-premise external connector for proper connection to your source system.

## Procedure

1.  In the Drupal on-premise , create a new OAuth 2.0 application for the Drupal on-premise external content connector.

    1.  Navigate to  and log in with  credentials.

    2.  

2.   for your new OAuth 2.0 application.

    1.  

    2.  


## What to do next

Provide the following items to your connector admin:

-   
-   

Your connector admin needs these items to configure a Drupal on-premise external content connector to retrieve basic pages and articles and security principals from your Drupal on-premise source system.

For details on creating and configuring a Drupal on-premise external content connector, see [Create a Drupal on-premise external content connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/search-administration/create-ext-cont-connector-drupal-onprem.md).

**Parent Topic:**[Drupal on-premise external content connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/search-administration/drupal-onprem-external-content-connector.md)

