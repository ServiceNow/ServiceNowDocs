---
title: Restart OT Discovery Collector on a Linux system
description: Perform manual restart of OT Discovery Collector when its configuration file has been refreshed, or if the OT Discovery Collector is unstable. You can perform manual restart only on the Collector installed in a Windows environment and for Linux-based agents that use systemd.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/operational-technology/restart-collector-on-linux.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Use the OT Discovery Collector, Operational Technology Discovery Collector, Operational Technology Native Discovery components, Operational Technology Discovery, Operational Technology]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Restart OT Discovery Collector on a Linux system

Perform manual restart of OT Discovery Collector when its configuration file has been refreshed, or if the OT Discovery Collector is unstable. You can perform manual restart only on the Collector installed in a Windows environment and for Linux-based agents that use `systemd`.

## Before you begin

Role required: admin

## Procedure

1.  Use SSH to access the Linux host.

2.  Use `sudo` or `su` to run the following command with root permissions.

    ```
    systemctl restart SNDiscoveryCollectors
    ```


## Result

The OT Discovery Collector restarts in the Linux environment.

**Parent Topic:**[Use the OT Discovery Collector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/use-ot-discovery-collector.md)

