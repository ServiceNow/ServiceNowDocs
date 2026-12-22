---
title: Omit network adapter secondary IP addresses in Linux discovery
description: Limit Linux discovery to specific network adapters and their primary IP addresses to improve performance by ignoring secondary IP addresses.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/itom-visibility/omit-adapter-secondary-ip-linux.html
release: brazil
product: ITOM Visibility
classification: itom-visibility
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Linux, Operating systems discovery, Data collected by ITOM Visibility, ITOM Visibility reference, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Omit network adapter secondary IP addresses in Linux discovery

Limit Linux discovery to specific network adapters and their primary IP addresses to improve performance by ignoring secondary IP addresses.

## About this task

Configuring the **network\_adapter\_exclusion\_list** system property ensures that only specified network adapters and their primary IP addresses are used during Linux discovery. Secondary IP addresses that are not named are automatically omitted.

## Before you begin

Role required: admin

## Procedure

1.  Select **All**.

2.  In the navigation filter, enter `sys_properties.list` and press Enter.

3.  In the **Name** field, search for `network_adapter_exclusion_list`.

4.  Select the **network\_adapter\_exclusion\_list** property.

5.  In the **Value** field, enter the network adapter associated with the NIC IP address to exclude it from deletion.

    The network adapter must be entered in one of the formats listed in the following table.

    |Format|Description|
    |------|-----------|
    |Single name|Single adapter name. For example: `bond0`.|
    |Regular expression matching multiple adapter names|Regular expression that matches multiple adapter names ending with one or more digits. For example: `bond\d+`.|
    |Multiple adapter names|Multiple adapter names, separated by commas, including regular expression. For example: `nic1,bond\d+`.|

6.  Select **Update**.


## Result

When the predefined schedule triggers Linux server discovery or a scheduled horizontal discovery runs, only the configured network adapters and their primary IP addresses are included. Secondary IP addresses are automatically omitted.

For more information, see [Schedule a horizontal discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/t_CreateADiscoverySchedule.md).

**Related topics**  


[Linux discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/itom-visibility/r_DataCollDiscoLinuxComputers.md)

