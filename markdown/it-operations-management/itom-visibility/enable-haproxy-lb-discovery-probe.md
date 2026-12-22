---
title: Enable HAProxy load balancer discovery with probes
description: If you prefer not to start using the default HAProxy pattern-based discovery, enable probe-based HAProxy discovery to continue using it instead.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/itom-visibility/enable-haproxy-lb-discovery-probe.html
release: brazil
product: ITOM Visibility
classification: itom-visibility
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [HAProxy using probes, Load balancers, Network device discovery, Data collected by ITOM Visibility, ITOM Visibility reference, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Enable HAProxy load balancer discovery with probes

If you prefer not to start using the default HAProxy pattern-based discovery, enable probe-based HAProxy discovery to continue using it instead.

## Before you begin

Role required: discovery\_admin

## Procedure

1.  Navigate to **All** &gt; **Discovery Definition** &gt; **CI Classification** &gt; **Processes**.

2.  In the **Name** field, search for `HAProxy`.

3.  Select the HAProxy classifier.

4.  In the **Triggers probe** related list, select **Edit**.

5.  Remove **Horizontal Pattern** from the Triggers probes List.

6.  From the Collection list, add **HAProxy - Get Configuration** and **HAProxy - Version** to the Triggers probe list.

7.  Select **Save**.


## What to do next

Schedule a horizontal discovery to discover HAProxy load balancer with probes. For more information, see [Schedule a horizontal discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/t_CreateADiscoverySchedule.md).

**Related topics**  


[HAProxy load balancer discovery using probes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/itom-visibility/c_LoadBalancerHAProxy.md)

