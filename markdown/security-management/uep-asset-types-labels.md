---
title: Security asset fields for asset types in unified exposure pipeline
description: Provides information about security asset fields added for various asset types in the unified exposure pipeline.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/uep-asset-types-labels.html
release: brazil
topic_type: reference
last_updated: "2026-11-03"
reading_time_minutes: 1
breadcrumb: [Reference, Unified Security Exposure Management, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Security asset fields for asset types in unified exposure pipeline

Provides information about security asset fields added for various asset types in the unified exposure pipeline.

## Security asset fields

Following are the security asset fields that are modified for all asset types:

-   Asset score
-   Is external API asset
-   Source
-   Tool last seen
-   Tool updated
-   First seen
-   Configuration item
-   CI class
-   Number
-   Source Asset ID

**Note:** Based on the asset type, few additional fields are added.

|Asset type|Added security asset fields that are specific to the asset type|
|----------|---------------------------------------------------------------|
|Host|Hostnames, Primary hostname, Local IP, External IP, MAC Addresses, Machine domain, OS Version, Serial number, Ports, Platform name, Platform type|
|Cloud|External ID, Resource type, Account ID, Region, Service name, Resource ID, Resource ID for deduping, Internal name, Runtime images, Cloud instance ID, Related cloud assets, Related cloud asset IDs, Related host asset IDs|
|VM Image|Operating system, Architecture, Cloud platform|
|Docker Image|Image tag, Image ID, Image SHA256, Image ID hash, Docker repo name, Image registry, Docker image URL, Platform, Base image, Layers, Docker file, Size mb, Environment, Image cluster|
|Domain|FQDN, Registered domain, Domain, Subdomain, Suffix, IP Addresses, DNS Record, Alias target, Registrar, Registration date, Expiration date, Country code, Extra EASM data|
|Code|Project name, Project URL, Code repo URL, Description, Owner, Provider, Languages, Ownership files, Last commit date, Latest commit author, Last scanned|

**Parent Topic:**[Unified Security Exposure Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/unified-security-exposure-management-reference.md)

