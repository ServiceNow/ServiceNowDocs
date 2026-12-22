---
title: Configure the date range for a visualization
description: Update the data time frame for individual visualizations on the Discovery Operations Monitor dashboard. By default, each visualization displays data from the last 7 days. You can extend the time frame up to 30 days, which is the maximum data retention period for this dashboard.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/discovery/config-time-frame-disco-op-mon.html
release: brazil
product: Discovery
classification: discovery
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [Discovery Operations Monitor dashboard, Insights, Discovery Admin Workspace, Exploring Discovery, Discovery, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure the date range for a visualization

Update the data time frame for individual visualizations on the Discovery Operations Monitor dashboard. By default, each visualization displays data from the last 7 days. You can extend the time frame up to 30 days, which is the maximum data retention period for this dashboard.

## Before you begin

Discovery Admin Workspace must be installed, starting with v1.15.0.

Role required: discovery\_adminor discovery\_operator

**Note:** The discovery\_operator role is available starting with Discovery Admin Workspace v1.23.0. For more information, see [Discovery Operator role access in Discovery Admin Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/daw-discovery-operator-access.md).

## Procedure

1.  Navigate to **Workspaces** &gt; **Discovery Admin Workspace** &gt; **Insights** &gt; **Discovery Operations Monitor**.

2.  Select **Edit**.

3.  Select the visualization you want to update.

4.  In the Configuration panel, under Data Sources, select the data source card for the visualization you want to update.

    For example, for the Transaction Duration visualization, select the **Discovery Transaction Load** card.\[Omitted image "disco-op-monitor-data-source.png"\] Alt text: Discovery Transaction Load card

    The Edit data source page displays.

5.  In the Filters section, select **Edit**.

6.  Select the **Last 7 Days** drop-down list to choose a new time frame for the filter condition.

    **Warning:** The list includes options beyond 30 days, but the dashboard retains data for a maximum of 30 days. Selecting a longer time frame doesn't display additional data.

7.  Select **Apply**.

    You're returned to the Discovery Operations Monitor dashboard. The visualization updates to display data for the selected time frame.

8.  Select **Exit editing mode**.


**Related topics**  


[Discovery Operations Monitor dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/disco-operations-monitor.md)

[Configure the time interval for a visualization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/config-interval-disco-op-mon.md)

[Common dashboard tasks in the in-line editor](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/common-dashboard-tasks.md)

