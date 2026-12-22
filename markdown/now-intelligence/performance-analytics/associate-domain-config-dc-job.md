---
title: Associate a domain configuration with a data collection job
description: To collect Performance Analytics indicator scores from the domains specified in a domain configuration, associate that domain configuration with a collection job.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/performance-analytics/associate-domain-config-dc-job.html
release: brazil
product: Performance Analytics
classification: performance-analytics
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [run as user, domain context, job association]
breadcrumb: [Domain configurations, Domain separation, Configure advanced features, Performance Analytics \(Indicator data sources\), Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Associate a domain configuration with a data collection job

To collect Performance Analytics indicator scores from the domains specified in a domain configuration, associate that domain configuration with a collection job.

## Before you begin

Role required: pa\_data\_collector or admin

The Performance Analytics - Domain Support plugin \(com.snc.pa.domain\_support\) must be activated.

## About this task

**Important:** Regardless of whether a domain configuration is used, the **Run as** user always determines the domain context of where the [data collection job](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/performance-analytics/performance-analytics-glossary.md) runs.

## Procedure

1.  Navigate to **All** &gt; **Platform Analytics Administration** &gt; **Data Collector** &gt; **Jobs**.

2.  Select a data collection job.

3.  In the **Domain Configurations** related list, click **Edit**.

4.  Select the domain configurations you want to associate with this job.

    A separate data collection job runs for each domain included in the configuration.

5.  Click **Save**.

6.  Modify the **Order** of the domain configuration.

    If multiple domain configurations are associated with a collection job, any overlap in the included domains may cause scores to be collected incorrectly. Only the scores collected for the domain configuration with the highest **Order** value are preserved for the overlapping domains.

    **Tip:** When using multiple domain configurations with a single job, ensure each domain configuration specifies a unique set of domains.


**Parent Topic:**[Grouping domains in Performance Analytics domain configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/performance-analytics/pa-domain-separation-msp.md)

