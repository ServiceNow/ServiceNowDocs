---
title: Disable SNMP-based NetApp storage cluster discovery
description: Disable the default SNMP-based NetApp storage cluster discovery and use REST-based discovery instead for enhanced security.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/itom-visibility/disable-snmp-netapp-discovery.html
release: brazil
product: ITOM Visibility
classification: itom-visibility
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [NetApp Server and Cluster, Storage discovery, Data collected by ITOM Visibility, ITOM Visibility reference, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Disable SNMP-based NetApp storage cluster discovery

Disable the default SNMP-based NetApp storage cluster discovery and use REST-based discovery instead for enhanced security.

## Before you begin

Role required: discovery\_admin

## Procedure

1.  Navigate to **All** &gt; **Discovery Definition** &gt; **CI Classification** &gt; **SNMP**.

2.  In the **Name** field, search for `NetApp Storage Server Cluster-Mode`.

3.  Select the NetApp Storage Server Cluster-Mode record.

4.  Clear the **Active** check box.

5.  Select **Update**.


## What to do next

Configure basic authentication credentials for a user with a read-only role. For more information, see [Basic authentication credentials](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/r_BasicAuthCredentialsForm.md).

**Related topics**  


[NetApp Server and Cluster discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/itom-visibility/netapp-discovery.md)

