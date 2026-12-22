---
title: Set up Alibaba Cloud service accounts
description: Create Alibaba Cloud infrastructure service accounts on the ServiceNow AI Platform to access your Alibaba Cloud account during Alibaba Cloud discovery.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery/set-up-alibaba-cloud-service-account.html
release: australia
product: Discovery
classification: discovery
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [Discovery for Alibaba Cloud, Discovery for cloud environment, Discovery, ITOM Visibility, IT Operations Management]
---

# Set up Alibaba Cloud service accounts

Create Alibaba Cloud infrastructure service accounts on the ServiceNow AI Platform to access your Alibaba Cloud account during Alibaba Cloud discovery.

## Before you begin

Verify that Alibaba Cloud API credentials have been created. For more information, see [Create Alibaba Cloud API Credentials](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/create-alibaba-cloud-api-credentials.md).

Retrieve the **Account ID**, which can be found under **Root Account** or **RAM User** in the Alibaba Cloud Console. For more information, see the [Alibaba Cloud documentation](https://www.alibabacloud.com/help/en).

Role required: discovery\_admin

## Procedure

1.  Select **All** and then enter `cmdb_ci_cloud_service_account.list` in the filter.

2.  Select **New**.

3.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|A unique name for the Alibaba Cloud service account.|
    |Account Id|Compartment ID, which is the Alibaba Cloud Account Identifier of the compartment associated with this service account.|
    |Discovery Credentials|Name of credentials created for an Alibaba Cloud.|
    |Datacenter URL|URL of the datacenter.|
    |Datacenter Type|The Alibaba Cloud datacenter \[cmdb\_ci\_Alibaba\_datacenter\].|
    |Accessor account|Account name associated to the discovery credentials.|

4.  Select **Submit**.


## What to do next

Create a schedule for Alibaba Cloud in [Discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/create-alibaba-cloud-discovery-schedule.md) or [Discovery Admin Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/create-alibaba-schedule-DAW.md).

**Parent Topic:**[Discovery for Alibaba Cloud](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/alibaba-cloud-discovery.md)

