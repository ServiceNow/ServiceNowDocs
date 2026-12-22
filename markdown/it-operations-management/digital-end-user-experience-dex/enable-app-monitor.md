---
title: Enable application monitoring
description: Turn on application monitoring to track performance metrics, diagnose issues, and address potential bottlenecks or failures before they affect users.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/digital-end-user-experience-dex/enable-app-monitor.html
release: brazil
product: Digital End-User Experience \(DEX\)
classification: digital-end-user-experience-dex
topic_type: task
last_updated: "2026-12-11"
reading_time_minutes: 1
keywords: [turn on monitoring, mcm monitoring, teams call quality, zoom monitoring, turn on metrics monitoring, advanced monitoring]
breadcrumb: [Application monitoring setup, Configure, Digital End-User Experience, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Enable application monitoring

Turn on application monitoring to track performance metrics, diagnose issues, and address potential bottlenecks or failures before they affect users.

## Before you begin

Confirm that the DEX plugin \(sn\_dex\) is installed.

Role required: sn\_dex.admin

## Procedure

1.  Navigate to **Workspaces** &gt; **Service Operations Workspace**.

2.  In the primary navigation pane, select the DEX Administration icon \(\[Omitted image "icon-administration.png"\] Alt text:\).

3.  On the Application management card, select **Configure applications**.

    The list of monitored applications appears.

4.  Select the name of the application for which you want to enable monitoring.

    To enable monitoring for more than one application, you can select the check boxes next to the applications and select **Turn on metrics monitoring** under **Actions**.

5.  If you're monitoring Microsoft Configuration Manager \(MCM\), Microsoft Teams, or DEX for Zoom, include **Advanced monitoring** by selecting **MCM - Only choose this option for MCM**, **MS Teams - Only choose this option for MS Teams**, or **Zoom - Only choose this option for Zoom**, from the drop-down list.

    **Note:**

    -   For more information about MCM monitoring, see [Advanced app metrics page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/adanced-app-metrics-page.md).
    -   For more information about Microsoft Teams call quality, see [Monitor Microsoft Teams call quality](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/monitor-teams-call-quality.md).
    -   For more information about Zoom call monitoring, see [Monitor Zoom call quality using DEX](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/monitor-zoom-call-quality-using-dex.md).
6.  Select **Save**.


