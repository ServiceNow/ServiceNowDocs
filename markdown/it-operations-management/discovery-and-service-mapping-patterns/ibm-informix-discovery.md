---
title: IBM Informix Dynamic Server discovery
description: The ServiceNow Discovery and Service Mapping applications can find and map the Informix Dynamic Server. Discovering some of these resources might require updating to the latest version of the Discovery and Service Mapping Patterns application from the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/discovery-and-service-mapping-patterns/ibm-informix-discovery.html
release: brazil
product: Discovery and Service Mapping Patterns
classification: discovery-and-service-mapping-patterns
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Available on-premise discovery patterns, Discovery patterns used by ITOM Visibility, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# IBM Informix Dynamic Server discovery

The ServiceNow Discovery and Service Mapping applications can find and map the Informix Dynamic Server. Discovering some of these resources might require updating to the latest version of the Discovery and Service Mapping Patterns application from the ServiceNow Store.

## Request apps on the Store

Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

## Prerequisites

-   **User**

    Provide a user with permissions to run the following commands without elevated rights:

    -   `$install_directory/bin/onstat -g dis`

        This command gets the status and configuration of Informix Dynamic server.

    -   `$install_directory/bin/dbaccess sysmaster`

        This command runs an sql query against the master schema.

    The same user must have read permission for the following directories:

    -   install\_directory + "/etc/sqlhosts

        Access to this directory is necessary to get information about the port, host, and service definition of the Informix Dynamic server.

    -   /etc/services

        Access to this directory is required to get information about the host service definition.

-   **Credentials**

    Configure SSH credentials in the Credentials module of the ServiceNow platform for accessing the server hosting the Informix Dynamic server.


## Data collected by Discovery during horizontal discovery

|Table and Field|Description|
|---------------|-----------|
|Informix Instance \[cmdb\_ci\_db\_informix\_instance\]|The Informix instance attributes.|
|tcp\_port|
|running\_process|
|version|
|install\_directory|
|config\_file|
|name|
|Informix Catalog \[cmdb\_ci\_db\_informix\_catalog\]|The database included in the Informix Instance.|
|database|

## CI relationships and references

The pattern creates the following relationships and references to support IBM Informix Dynamic Server discovery. References link to records in other tables and don't appear in the CI Relationship \[cmdb\_rel\_ci\] table.

|CI|Relationship|CI|
|---|------------|---|
|Informix Instance \[cmdb\_ci\_db\_informix\_instance\]|Contains::Contained by|Informix Catalog \[cmdb\_ci\_db\_informix\_catalog\]|

|CI|Field|Referenced CI|
|---|-----|-------------|
|Informix Catalog \[cmdb\_ci\_db\_informix\_catalog\]|Database instance \[database\_instance\]|Informix Instance \[cmdb\_ci\_db\_informix\_instance\]|

## Top-down

During top-down discovery, Service Mapping discovers connections between the Informix Instance and the Informix Catalogs that the instance contains. The connections display as an inclusion on the service map.

**Parent Topic:**[Available on-premise discovery patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery-and-service-mapping-patterns/available-patterns.md)

