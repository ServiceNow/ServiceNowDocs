---
title: Discover datacenters only for new cloud accounts
description: If you have multiple cloud accounts and datacenters in AWS, Azure, and GCP, you can discover datacenters for new cloud accounts only, instead of refreshing the entire list.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery-and-service-mapping-patterns/discover-datacenter-only-new-account.html
release: australia
product: Discovery and Service Mapping Patterns
classification: discovery-and-service-mapping-patterns
topic_type: task
last_updated: "2026-11-26"
reading_time_minutes: 2
breadcrumb: [Discovery patterns used by ITOM Visibility, ITOM Visibility, IT Operations Management]
---

# Discover datacenters only for new cloud accounts

If you have multiple cloud accounts and datacenters in AWS, Azure, and GCP, you can discover datacenters for new cloud accounts only, instead of refreshing the entire list.

## Before you begin

-   Verify that you're using at least Zurich Patch 2.
-   Verify that the **glide.discovery.cdu.auto\_refresh\_sub\_accounts\_and\_ldcs** system property is set to true. For more information, see [Create Discovery schedules for cloud resources](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/discovery-manager.md).

Role required: discovery\_admin

## About this task

When the `cloud.discovery.refresh_datacenter_for_new_member_account` system property is set to true, Discovery refreshes datacenters only for newly added accounts. If you enable a new region in an existing member account, a Discovery schedule that selects specific datacenters doesn't discover that region for the account. Schedules that include all datacenters and schedules for a single account aren't affected.

To include the missing datacenter, edit and save the Discovery schedule again. For more information on Discovery schedules, see:

-   [Create an AWS Discovery schedule in Discovery Admin Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/create-AWS-schedule-DAW.md)
-   [Create an Azure Discovery schedule in Discovery Admin Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/create-azure-schedule-DAW.md)
-   [Create a GCP Discovery schedule in Discovery Admin Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/create-gcp-schedule-DAW.md)

## Procedure

1.  Navigate to **All** &gt; **System Properties** &gt; **All Properties**.

2.  In the **Name** column, search for `cloud.discovery.refresh_datacenter_for_new_member_account`.

3.  Select the **cloud.discovery.refresh\_datacenter\_for\_new\_member\_account** property.

4.  In the **Value** field, enter **true**.

5.  Select **Update**.


## What to do next

Either execute discovery immediately or wait until the predefined schedule triggers the discovery. For more information, see [Create a discovery schedule in Cloud Discovery Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/cloud-operations-disco-create-schedule.md).

**Parent Topic:**[Discovery patterns used by ITOM Visibility](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/c_MappingPatternsCustomization.md)

**Previous topic:**[Activate a disabled pattern](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/activate-disabled-pattern.md)

**Next topic:**[Improved query performance with direct field population in CI tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/query-service-account-ldc-fields.md)

**Related topics**  


[AWS discovery using patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/data-discovered-aws-patterns.md)

[Microsoft Azure Cloud discovery using patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/azure-cloud-discovery-patterns.md)

[Google Cloud Platform \(GCP\) Cloud discovery using Patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/gcp-cloud-discovery-patterns.md)

