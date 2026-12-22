---
title: Upgrade issues
description: What to do when monitors don't work after upgrading synthetic monitoring.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/troubleshoot-sm-mid.html
release: brazil
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Troubleshoot, Reference, Synthetic monitoring, ITOM AIOps, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Upgrade issues

What to do when monitors don't work after upgrading synthetic monitoring.

## Condition

After upgrading synthetic monitoring, monitors remain in unknown state.

## Cause

After upgrading synthetic monitoring, if the monitor is hosted on a MID Server, the server must be restarted to re-recognize the hosted monitors.

## Remedy

Restart the MID Server. See [Manually start, stop, and restart a MID Server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/t_InstallMIDServerAsWinService.md).

**Parent Topic:**[Troubleshoot synthetic monitors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/troubleshoot-synthetic-monitors.md)

**Related topics**  


[Synthetic monitor status definitions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/synthetic-monitor-status-definitions.md)

