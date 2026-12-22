---
title: Disable Docker container CI discovery
description: Configure Docker discovery to collect image CIs only, instead of both image and container CIs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/discovery/disable-docker-container-discovery.html
release: brazil
product: Discovery
classification: discovery
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [Kubernetes discovery, Docker container, ITOM Licensing V4]
breadcrumb: [Kubernetes discovery using patterns, Discovery for containerized resources, Discovery, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Disable Docker container CI discovery

Configure Docker discovery to collect image CIs only, instead of both image and container CIs.

## Before you begin

-   Verify that you have at least version 1.31.0 of Discovery and Service Mapping Patterns.
-   Check your entitlements to determine whether you have access to 2026 Packaging SKU.

Role required: discovery\_admin \(granted automatically with 2026 Packaging SKU\)

## About this task

In large environments, container instances can generate a high volume of CIs. The **sn\_itom\_pattern.bring\_discovery\_container** system property controls discovery behavior for the Kubernetes, Kubernetes Event, Docker Pattern, and Amazon AWS - ECS patterns.

Use this property to discover both Docker container and Docker image CIs, or only Docker image CIs.

By default, the property is set to true and both Docker Container \[cmdb\_ci\_docker\_container\] and Docker Image \[cmdb\_ci\_docker\_image\] are populated. When set to false, only Docker Image \[cmdb\_ci\_docker\_image\] is populated.

## Procedure

1.  Select **All**.

2.  In the navigation filter, enter `sys_properties.list` and press Enter.

3.  In the **Name** column, search for `sn_itom_pattern.bring_discovery_container`.

4.  Select the **sn\_itom\_pattern.bring\_discovery\_container** system property.

5.  In the **Value** field, enter `false`.

    To discover both Docker container and Docker image CIs, set the value to `true`.

6.  Select **Update**.


## What to do next

Run discovery again to apply the changes.

**Parent Topic:**[Kubernetes discovery using patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/kubernetes-discovery.md)

