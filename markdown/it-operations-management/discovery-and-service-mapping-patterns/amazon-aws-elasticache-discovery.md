---
title: Amazon ElastiCache discovery with Patterns
description: Discovery and Service Mapping Patterns finds Redis clusters deployed as part of the ElastiCache service. Discovering some of these resources might require updating to the latest version of the Discovery and Service Mapping Patterns application from the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/discovery-and-service-mapping-patterns/amazon-aws-elasticache-discovery.html
release: brazil
product: Discovery and Service Mapping Patterns
classification: discovery-and-service-mapping-patterns
topic_type: reference
last_updated: "2026-12-14"
reading_time_minutes: 2
breadcrumb: [AWS discovery, Available cloud discovery patterns, Discovery patterns used by ITOM Visibility, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Amazon ElastiCache discovery with Patterns

Discovery and Service Mapping Patterns finds Redis clusters deployed as part of the ElastiCache service. Discovering some of these resources might require updating to the latest version of the Discovery and Service Mapping Patterns application from the ServiceNow Store.

Amazon ElastiCache is a fully managed, in-memory caching service available on AWS. ElastiCache is compatible with both Redis and Memcached, but the pattern collects information only for Redis.

## Prerequisites

-   Install the Discovery and Service Mapping Patterns application from the ServiceNow Store.
-   Configure an AWS Service Account with valid credentials on the ServiceNow instance with permission to run the following APIs:
    -   `https://elasticache.{region}.amazonaws.com?Action=DescribeReplicationGroups&Version=2015-02-02`
    -   `https://tagging.{region}.amazonaws.com {"ResourceTypeFilters":[]}`

## Verify the REST API permissions

Download the [Cloud Discovery patterns spreadsheet](https://downloads.docs.servicenow.com/resource/enus/api/servicenow-discovery-patterns-api-details.xlsx) so you can grant user permissions required for running the Discovery patterns. In addition to permissions, the spreadsheet also includes useful information such as pattern names, types, CI Classes, and links to vendor documentation. New patterns are available quarterly, so check periodically to be sure you have the latest version of the spreadsheet.

**Note:** You can test the AWS REST APIs using Postman API platform. For more information, see the [How to test AWS REST API using POSTMAN \[KB0782183\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB0782183) article in the Now Support Knowledge Base.

## Data collected by Discovery during horizontal discovery

Discovery populates the data in the CMDB when running the Amazon AWS ElastiCache pattern.

|Field|Description|
|-----|-----------|
|Cluster ID \[cluster\_id\]|Amazon Resource Name \(ARN\) of the replication group.|
|Name \[name\]|Name of the replication group.|

|Field|Description|
|-----|-----------|
|Object ID \[object\_id\]|ARN of the node.|
|Name \[name\]|Name of the node.|
|Fully qualified domain name \[fqdn\]|Fully qualified domain name of the node read endpoint.|
|TCP port\(s\) \[tcp\_port\]|Port that the node read endpoint uses.|
|Type \[type\]|Type of database. The value is set to **elastiCache-redis**.|

## CI relationships and references

The Amazon AWS ElastiCache pattern creates the following relationships and references to support Amazon ElastiCache discovery. References link to records in other tables and don't appear in the CI Relationship \[cmdb\_rel\_ci\] table.

|CI|Relationship|CI|
|---|------------|---|
|Cloud DataBase Cluster \[cmdb\_ci\_cloud\_db\_cluster\]|Cluster of::Cluster|Cloud DataBase \[cmdb\_ci\_cloud\_database\]|
|Cloud DataBase Cluster \[cmdb\_ci\_cloud\_db\_cluster\]|Hosted on::Hosts|AWS Datacenter \[cmdb\_ci\_aws\_datacenter\]|
|Cloud DataBase \[cmdb\_ci\_cloud\_database\]|Hosted on::Hosts|AWS Outpost Infrastructure \[cmdb\_ci\_aws\_outpost\_infrastructure\]\*|

\*Starting with Discovery and Service Mapping Patterns version 1.37.0, databases that are hosted on an AWS Outpost are also listed with the other AWS Outpost resources. To view the list, navigate to **All** &gt; **Configuration** &gt; **AWS** &gt; **AWS Outpost Databases**.

|CI|Field|Referenced CI|
|---|-----|-------------|
|Key Value \[cmdb\_key\_value\]|Configuration item \[configuration\_item\]|Cloud DataBase Cluster \[cmdb\_ci\_cloud\_db\_cluster\]|
|Key Value \[cmdb\_key\_value\]|Configuration item \[configuration\_item\]|Cloud DataBase \[cmdb\_ci\_cloud\_database\]|

## AWS tag discovery

The Amazon AWS ElastiCache pattern collects tags and populates them in the Key Value \[cmdb\_key\_value\] table.

|Field|Description|
|-----|-----------|
|Key \[key\]|Tag name.|
|Value \[value\]|Tag value.|
|Configuration item \[configuration\_item\]|References the Cloud DataBase Cluster \[cmdb\_ci\_cloud\_db\_cluster\] or Cloud DataBase \[cmdb\_ci\_cloud\_database\] table.|

**Parent Topic:**[AWS discovery using patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery-and-service-mapping-patterns/data-discovered-aws-patterns.md)

**Related topics**  


[AWS Outpost pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery-and-service-mapping-patterns/aws-outpost-pattern.md)

