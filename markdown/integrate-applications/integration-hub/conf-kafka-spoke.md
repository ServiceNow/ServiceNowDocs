---
title: Confluent Kafka REST Proxy Spoke
description: Integrates your ServiceNow instances with the Kafka cluster through Confluent Kafka REST Proxy API.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/integration-hub/conf-kafka-spoke.html
release: brazil
product: Integration Hub
classification: integration-hub
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 2
breadcrumb: [Integration Hub spokes, Build integrations, Integration Hub, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Confluent Kafka REST Proxy Spoke

Integrates your ServiceNow instances with the Kafka cluster through Confluent Kafka REST Proxy API.

## Request apps on the Store

Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

## Integration Hub subscription

**Important:** Starting with the Brazil release, the Confluent Kafka REST Proxy plugin is being prepared for future deprecation. It will no longer be activated on new instances and will be hidden from the plugin catalog, but remains supported for existing deployments. For new implementations, [Stream Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/stream-connect-apache-kafka.md) is the recommended path forward.

This spoke requires an Integration Hub subscription. For more information, see [Legal schedules - IntegrationHub overview](https://www.servicenow.com/content/dam/servicenow-assets/public/en-us/doc-type/legal/snc-addendum-integrationhub.pdf).

## Spoke version

Confluent Kafka REST Proxy Spoke v1.0.0 is the latest version. For version history of the spoke, see [Confluent Kafka REST Proxy Spoke release notes](https://www.servicenow.com/docs/r/store-release-notes/store-integrationhub-rn-confluent-kafka-rest-proxy.html).

## Supported versions

This spoke was built for Confluent REST Proxy API v2.

## Spoke dependencies

If you’re having trouble installing the app, ensure that the dependent plugin, ServiceNow IntegrationHub Runtime \(com.glide.hub.integration.runtime\) is installed.

**Note:** The plugin is a licensable feature and requires appropriate licenses, if used outside the spoke implementation.

## Spoke actions

The Confluent Kafka REST Proxy spoke provides actions to automate tasks when events occurs in your ServiceNow instance. Available actions include:

|Action|Description|
|------|-----------|
|Assign Consumer Instance to Topic Partition|Assigns a list of partitions to this consumer manually.|
|Commit Consumer Offsets|Commits a list of offsets for the consumer. When the post body is empty, all the records that have been fetched by the consumer instance are committed.|
|Create a Consumer Instance within a Consumer Group|Creates a consumer instance within Kafka consumer group.|
|Delete Consumer Instance|Destroys the consumer instance.|
|Get Kafka Partition Details For A Topic|Retrieves partition details for a Kafka topic.|
|Get Messages|Retrieves messages from a Kafka topic.|
|Publish Message|Produces messages to a Kafka topic.|

## Connection and credential alias requirements

Integration Hub uses aliases to manage connection and credential information, and OAuth credentials. Using an alias eliminates the need to configure multiple credentials and connection information profiles when using multiple environments. If the connection or credential information changes, you don't need to update any actions that use the connection.

For information about setting up the spoke, see [Set up the Confluent Kafka REST Proxy spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/setup-kafka-spoke.md).

