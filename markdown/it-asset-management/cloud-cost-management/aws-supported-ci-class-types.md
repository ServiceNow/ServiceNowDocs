---
title: Supported CI class types for Amazon AWS Cloud services
description: Supported CI class types for AWS enable assigning cost and usage data correctly using the CI placement process. The CI placement process places a subset of CIs into corresponding CI tables that are used in the recommendation generation process for Cloud Cost Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/cloud-cost-management/aws-supported-ci-class-types.html
release: brazil
product: Cloud Cost Management
classification: cloud-cost-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Cloud Cost Management reference, Cloud Cost Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Supported CI class types for Amazon AWS Cloud services

Supported CI class types for AWS enable assigning cost and usage data correctly using the CI placement process. The CI placement process places a subset of CIs into corresponding CI tables that are used in the recommendation generation process for Cloud Cost Management.

**Note:** All the supported CI class types are placed after the Cumulus Unsupported CI Placement scheduled job runs daily. Some of the CI class types are placed immediately after Billing Download job execution.

|All supported CI class types|CI class types that are placed immediately after job execution|
|----------------------------|--------------------------------------------------------------|
|cmdb\_ci\_storage\_vol\_snapshot|cmdb\_ci\_vm\_instance|
|cmdb\_ci\_cloud\_database|cmdb\_ci\_cloud\_database|
|cmdb\_ci\_storage\_volume|cmdb\_ci\_storage\_volume|
|cmdb\_ci\_cloud\_gateway|cmdb\_ci\_storage\_vol\_snapshot|
|cmdb\_ci\_dynamodb\_table| |
|cmdb\_ci\_cloud\_object\_storage| |
|cmdb\_ci\_network| |
|cmdb\_ci\_cloud\_function| |
|cmdb\_ci\_vm\_instance| |
|cmdb\_ci\_kubernetes\_cluster| |

**Parent Topic:**[Cloud Cost Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/cloud-cost-management/reference-cloudinsights.md)

