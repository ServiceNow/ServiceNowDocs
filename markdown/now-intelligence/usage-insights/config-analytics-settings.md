---
title: Enable Usage Insights for specific applications
description: You can enable or turn off Usage Insights for specific Core UI, Next Experience, and Mobile applications on the Usage Insights Settings table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/usage-insights/config-analytics-settings.html
release: brazil
product: Usage Insights
classification: usage-insights
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Enable Usage Insights, Configuring Usage Insights, Usage Insights, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Enable Usage Insights for specific applications

You can enable or turn off Usage Insights for specific Core UI, Next Experience, and Mobile applications on the Usage Insights Settings table.

## Before you begin

Role required: analytics\_admin, mobile\_analytics\_admin, web\_analytics\_admin, or portal\_analytics\_admin

## Procedure

1.  Navigate to **All** &gt; **Platform Analytics Administration** &gt; **Usage Insights Settings** &gt; **Settings**.

2.  On the list, locate the record for the application you want to enable analytics tracking on.

    The application name is listed in the **Name** column.

3.  Select the name of the application.

4.  On the form, select **Active**.

5.  Select **Update**.

    \[Omitted image "uxa-enable-application.png"\] Alt text: Enable the Usage Insights application

    **Note:** ServiceNow collects basic usage data to improve products and services even when Usage Insights is inactive.


## What to do next

Assign a web\_analytics\_viewer or portal\_analytics\_viewer role to users to enable them to view the Usage Insights application.

[Track Usage Insights in Service Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/create-sp-analytics-settings.md) to monitor key performance indicators with the Usage Insights application.

**Parent Topic:**[Enable Usage Insights](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/usage-insights/enable-user-experience-analytics.md)

