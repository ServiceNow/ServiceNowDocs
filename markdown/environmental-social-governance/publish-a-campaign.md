---
title: Publish a campaign
description: Publish a campaign to start generating campaign cycles and metric data tasks for its metrics.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/environmental-social-governance/publish-a-campaign.html
release: brazil
topic_type: task
last_updated: "2026-08-04"
reading_time_minutes: 1
keywords: [publish campaign, campaign cycle, pending publication]
breadcrumb: [Configuring GRC: Metrics, GRC: Metrics, Operational Sustainability Management]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Publish a campaign

Publish a campaign to start generating campaign cycles and metric data tasks for its metrics.

## Before you begin

-   The campaign must have at least one metric and a data owner. For more information, see [Add or remove entities and metrics from a campaign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/environmental-social-governance/add-or-remove-entities-and-metrics-from-a-campaign.md) and [Configure data owner and approver assignments for a campaign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/environmental-social-governance/configure-data-owner-and-approver-assignments-for-a-campaign.md).
-   The campaign must be in the **Pending publication** state. The campaign moves to this state after it has at least one metric and a data owner.
-   Role required: sn\_grc\_metric.manager

## Procedure

1.  Navigate to **All** &gt; **Operational Sustainability Management** &gt; **Operational Sustainability Workspace**.

2.  Select the List icon \[Omitted image "image.ListsIcon"\] Alt text:.

3.  In the Default lists tabs, navigate to **Metrics** &gt; **Campaigns**.

4.  Open the campaign.

5.  Select **Publish**.


## Result

The campaign moves to the **Published** state. The group, calendar, and frequency fields lock, and the campaign begins generating campaign cycles based on its frequency and first run date.

The system doesn't create the campaign cycle or its metric data tasks when you publish it. The cycle appears on the **Campaign cycles** tab of the campaign after the scheduled job `Execute Metrics` next runs. The cycle also appears after you run **Execute** on a metric. The first cycle is for the period that includes the first run date.

**Important:** Publish the campaign before you run **Execute** on its metrics. If you run a metric first, the system creates the metric data and task without linking them to a campaign cycle. Because data already exists for the latest period, the system then doesn't generate a cycle after you publish.

The **Next run date** field now appears on the campaign. It shows the date the next data collection cycle begins. You can change it, but not to a date earlier than the first run date.

**Parent Topic:**[Configuring GRC: Metrics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/environmental-social-governance/configuring-grc-metrics.md)

