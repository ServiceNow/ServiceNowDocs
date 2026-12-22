---
title: Restart OT Discovery Collector on a Windows system
description: Perform manual restart of the OT Discovery Collector when its configuration file has been refreshed, or if it is unstable. You can perform manual restart only on Collectors installed in a Windows environment and for Linux-based agents that use systemd.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/operational-technology/restart-discovery-collector-on-windows.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Use the OT Discovery Collector, Operational Technology Discovery Collector, Operational Technology Native Discovery components, Operational Technology Discovery, Operational Technology]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Restart OT Discovery Collector on a Windows system

Perform manual restart of the OT Discovery Collector when its configuration file has been refreshed, or if it is unstable. You can perform manual restart only on Collectors installed in a Windows environment and for Linux-based agents that use `systemd`.

## Before you begin

Role required: admin

## Procedure

1.  On a windows system, navigate to the host where the OT Discovery Collector is running.

2.  Open the Services dialog in Windows.

3.  Select SNDiscoveryCollectors.

4.  Select **Restart the service**.


## Result

The OT Discovery Collector restarts in the Windows environment.

**Parent Topic:**[Use the OT Discovery Collector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/use-ot-discovery-collector.md)

