---
title: Collect web usage data using Agent Client Collector for Visibility Content
description: Track website visits across your organization and gain visibility into web applications your users access using Agent Client Collector for Visibility Content \(ACC-VC\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/agent-client-collector/collect-web-data-usage-accvc.html
release: australia
product: Agent Client Collector
classification: agent-client-collector
topic_type: task
last_updated: "2026-11-23"
reading_time_minutes: 3
keywords: [ACC-V, web usage, monitoring, visibility content]
breadcrumb: [ACC deployment - servers, Configuring Agent Client Collector, Agent Client Collector, IT Operations Management]
---

# Collect web usage data using Agent Client Collector for Visibility Content

Track website visits across your organization and gain visibility into web applications your users access using Agent Client Collector for Visibility Content \(ACC-VC\).

## Before you begin

Verify that the following components are installed in your environment:

-   Agent Client Collector Framework \(ACC-F\)
-   Agent Client Collector for Visibility Content
-   ITOM URL Discovery \(sn\_itom\_url\_disc\)
-   The DEX Browser Extension 4.1.0 or higher is enabled on the host. For setup steps, see [Enable DEX browser extension](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/digital-end-user-experience-dex/enable-dex-browser-extension.md).

Role required: sn\_acc\_vis\_content.application\_admin and discovery\_admin

## About this task

Web data collection is enabled on Windows and macOS platforms.

Web data collection is supported on Google Chrome and Microsoft Edge browsers.

ACC-VC can collect web usage data in the following modes:

-   Configured monitoring \(tracks only preconfigured websites\)
-   Full monitoring \(captures domain-level website access activity from supported Chromium-based browsers on managed corporate devices\). Automatically captures domain-level usage data from managed Windows and macOS devices and stores it in the User Web Usage \(sn\_acc\_vis\_content\_user\_web\_usage\) table.

For details on URL Discovery, see [URL Discovery insights dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/url-disco-insights.md) and [Discovery Admin Workspace Settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/discovery-admin-workspace-setup.md).

## Procedure

1.  Navigate to **Workspaces** &gt; **Discovery Admin Workspace** &gt; **Settings** &gt; **URL Discovery**.

2.  In the **Broad URL Discovery** section, turn on the **Discover all URLs** toggle.

    Turning on the toggle sets the **sn\_itom\_url\_disc.enable\_full\_monitoring** property to true, which activates the VISC Get URL Metrics monitoring policy. The system begins collecting web usage data from managed devices, and full monitoring of web usage data is enabled for all websites visited on Chromium-based browsers. Turning off the toggle deactivates the policy.

3.  Configure the data retention period.

    The default retention period is 7 days.

    1.  Navigate to **All** &gt; **System Properties** &gt; **All Properties**.

    2.  Search for the **sn\_acc\_vis\_content.web\_usage\_retention\_days** property and select it.

    3.  Set the desired number of days in the **Value** field.

        Records older than the set value are automatically deleted. The system updates the auto-flush retention period for the User Web Usage \(sn\_acc\_vis\_content\_user\_web\_usage\) and Application Domain \(sn\_acc\_vis\_content\_application\_domain\) tables.

4.  To collect detailed metrics for specific URLs, add the URLs to targeted URL discovery.

    You can add URLs individually or in bulk in the Targeted URL discovery list. For details, see [Discovery Admin Workspace Settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/discovery-admin-workspace-setup.md).

    The URL begins collecting detailed metrics.


## Result

The ACC agent on each managed device monitors URL activity from Chromium-based browsers and stores the data locally. At scheduled intervals \(default: after every 24 hours\), the agent runs the VISC Get URL Metrics check and sends the data to your instance. The data is processed and stored in the User Web Usage \(sn\_acc\_vis\_content\_user\_web\_usage\) table, with daily aggregation jobs updating domain-level totals. For details about the VISC Get URL Metrics policy, see [Agent Client Collector for Visibility Content default checks and policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/acc-visibility-checks-policies.md).

For targeted URLs, the VISC Get targeted URL metrics check runs daily under the VISC Get application metric policy. The check gathers per-day usage metrics for each monitored URL from each managed device and sends the data to your instance, where it is stored in the sn\_acc\_vis\_content\_url\_daily\_metric table.

## What to do next

After enabling web usage collection, you can view the collected data in the User Web Usage \(sn\_acc\_vis\_content\_user\_web\_usage\) table. You can monitor aggregated domain-level statistics in the Application Domain \(sn\_acc\_vis\_content\_application\_domain\) table. Data aggregates from the User Web Usage table to the Application Domain table, including total page views, total unique users, last accessed time, and daily page view trends. By default, this job runs daily.

To view the data collected for targeted URLs, open the sn\_acc\_vis\_content\_url\_daily\_metric and sn\_acc\_vis\_content\_url\_aggregated\_metric tables. For details on these tables, see [Web usage data collection tables and fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/web-usage-collection-tables.md).

**Parent Topic:**[Deploying Agent Client Collector on servers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/acc-server-deployment.md)

