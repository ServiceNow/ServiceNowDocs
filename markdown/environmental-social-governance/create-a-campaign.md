---
title: Create a campaign
description: Create a campaign to group manual, calculated, and automated metrics into a single unit for collection, review, and approval.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/environmental-social-governance/create-a-campaign.html
release: brazil
topic_type: task
last_updated: "2026-08-04"
reading_time_minutes: 1
keywords: [create a campaign, campaigns, metric campaign]
breadcrumb: [Configuring GRC: Metrics, GRC: Metrics, Operational Sustainability Management]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Create a campaign

Create a campaign to group manual, calculated, and automated metrics into a single unit for collection, review, and approval.

## Before you begin

-   The `sn_esg.metric_campaign` system property must be enabled to add new campaigns. For steps, see [Enable campaigns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/environmental-social-governance/enable-campaigns.md).
-   Role required: sn\_grc\_metric.manager

## About this task

The group, calendar, and frequency you select define the campaign's metric set. These fields can be changed during setup, but they lock once the campaign is published. A checkmark appears next to each section in the left panel once that section has at least one required record.

## Procedure

1.  Navigate to **All** &gt; **Operational Sustainability Management** &gt; **Operational Sustainability Workspace**.

2.  Select the List icon \[Omitted image "image.ListsIcon"\] Alt text:.

3.  In the Default lists tabs, navigate to **Metrics** &gt; **Campaigns**.

4.  Select **New**.

5.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Name of the campaign.|
    |Description|Description of the campaign.|
    |Active|Option to make the campaign active. This option is selected by default.|
    |Group|Group of metrics to include in the campaign.|
    |Calendar|Calendar used to determine metric period dates.|
    |Frequency|How often the campaign runs.|
    |First run date|Date the first data collection cycle begins.|
    |Due date offset|Number of days after the end of each cycle period that metric data tasks are due. This value takes the place of the due date offset on the metric definitions in the campaign.|
    |Additional comments|Additional information about the campaign.|

6.  Select **Save**.


## What to do next

To be able to publish the campaign, add at least one entity, review its metric, and set a data owner in the **Assignment** &gt; **Owners** section of the campaign. The campaign then moves to the Pending publication state. For more information, see [Add or remove entities and metrics from a campaign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/environmental-social-governance/add-or-remove-entities-and-metrics-from-a-campaign.md).

**Parent Topic:**[Configuring GRC: Metrics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/environmental-social-governance/configuring-grc-metrics.md)

