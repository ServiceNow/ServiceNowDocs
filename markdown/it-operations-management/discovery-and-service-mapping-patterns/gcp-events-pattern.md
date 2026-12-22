---
title: GCP Events pattern-based discovery
description: Discovery uses event patterns to update GCP component data in near real-time. Discovering some of these resources might require updating to the latest version of the Discovery and Service Mapping Patterns application from the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery-and-service-mapping-patterns/gcp-events-pattern.html
release: australia
product: Discovery and Service Mapping Patterns
classification: discovery-and-service-mapping-patterns
topic_type: reference
last_updated: "2026-11-29"
reading_time_minutes: 1
keywords: [GCP Events, Google Cloud Platform Events, GCP event discovery, GCP patterns]
breadcrumb: [GCP discovery, Available cloud discovery patterns, Discovery patterns used by ITOM Visibility, ITOM Visibility, IT Operations Management]
---

# GCP Events pattern-based discovery

Discovery uses event patterns to update GCP component data in near real-time. Discovering some of these resources might require updating to the latest version of the Discovery and Service Mapping Patterns application from the ServiceNow Store.

## Pattern-based discovery and mapping requirements

Verify the GCP discovery prerequisites section in [Google Cloud Platform \(GCP\) Cloud discovery using Patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/gcp-cloud-discovery-patterns.md).

## Events discovered by Discovery during horizontal discovery

When GCP components change state, events are created. Discovery uses event patterns to detect these changes and update the CMDB.

Event patterns monitor changes to GCP resources and update the CIs that the parent discovery pattern populates. All three event patterns update networking data that the Google Cloud Platform \(GCP\) - Networking pattern collects: Cloud Network, Cloud Subnet, Network ACL, and Network ACL Rule. For more information, see [GCP Networking pattern-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/gcp-networking-pattern.md).

|Pattern|CI|
|-------|---|
|Google Cloud Platform \(GCP\) - Networking - Events|Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\]|
|Google Cloud Platform \(GCP\) - Networking Firewall - Events|Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\]|
|Google Cloud Platform \(GCP\) - Subnetwork - Events|Cloud Service Account \[cmdb\_ci\_cloud\_service\_account\]|

**Parent Topic:**[Google Cloud Platform \(GCP\) Cloud discovery using Patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/gcp-cloud-discovery-patterns.md)

