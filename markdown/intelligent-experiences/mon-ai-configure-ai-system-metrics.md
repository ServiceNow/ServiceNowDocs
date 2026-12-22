---
title: Configure metrics evaluated for an AI system
description: Add or remove metrics for a specific AI system to tailor evaluation coverage without changing your organization's global metric configuration.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/mon-ai-configure-ai-system-metrics.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Monitoring an AI system, Working with AI asset records, Discover and manage AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Configure metrics evaluated for an AI system

Add or remove metrics for a specific AI system to tailor evaluation coverage without changing your organization's global metric configuration.

## Before you begin

**Note:** Users with the sn\_ai\_asset\_mgmt.ai\_asset\_owner role can configure metrics only for AI systems that they manage.

Role required: sn\_ai\_asset\_mgmt.ai\_asset\_owner, or sn\_ai\_governance.ai\_steward and sn\_ai\_observe.ai\_observability\_admin

## About this task

The metrics evaluated for an AI system come from your organization's global metric configuration by default. However, you might apply specific metrics for individual AI systems. For example, to check a customer-facing agent for profanity when profanity isn't part of your global safety configuration, you can add or remove the metric for that system specifically. Changes made here don't affect any other AI system or your global configuration.

## Procedure

1.  Navigate to the **Monitor** tab for the AI system that you want to configure in one of the following ways:

    -   Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Inventory**. Select the AI system asset and then select the **Monitor** tab.
    -   Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Insights** &gt; **Monitor** and select a system name in the **AI systems ranked by score** widget.
    -   Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Insights** &gt; **Monitor** &gt; **Evaluated sessions** and select the AI system name in the **AI system** column.
2.  Configure which metrics to score for this asset.

    **Important:** Adding more metrics increases the visibility you gain into each session, but also increases assist usage to evaluate it. Select the metrics that give you the insight you need.

<table id="choicetable_configure_metrics"><thead><tr><th align="left" id="d374068e170">

Scenario

</th><th align="left" id="d374068e173">

Steps

</th></tr></thead><tbody><tr><td id="d374068e179">

**Configuring for the first time**

</td><td>

1.  In the **Metrics evaluated** card, select **Setup asset specific metrics**.
2.  Find a specific metric using the search box or the **All**, **Quality**, and **Safety** tabs.
3.  Select the check box next to each metric that you want to evaluate for this AI system.


</td></tr><tr><td id="d374068e215">

**Modifying an existing configuration**

</td><td>

1.  In the **Metrics evaluated** card, select the settings icon.
2.  Find a specific metric using the search box or the **All**, **Quality**, and **Safety** tabs.
3.  Select or clear check boxes to add or remove metrics.


</td></tr></tbody>
</table>3.  Select **Save metric**.

    A confirmation message appears summarizing the change, and the **Metrics evaluated** card updates to reflect it. If a metric you're removing is currently used in a published evaluation template or a compliance evaluation, the change isn't saved, and you're shown which templates or evaluations are using it so you can resolve that first.


## What to do next

To change how often a metric is evaluated for this AI system, an AI steward can adjust the sample rate from the evaluation settings. For an external AI system, each metric has its own sample rate, which you can set for individual assets. See [Configure asset-specific metrics for external AI systems](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-configure-asset-metrics-external.md). For a ServiceNow AI system, a single sample rate applies to all metrics for all assets. See [Configure global metrics for ServiceNow AI systems](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-configure-global-metrics-servicenow.md).

**Parent Topic:**[Monitoring an AI system](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-asset-monitor.md)

