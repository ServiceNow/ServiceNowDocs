---
title: Duration calculations
description: Durations in Usage Insights have specific calculations. Review these equations to understand the average duration per page and percentage time on site values.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/usage-insights/uxa-duration-calculations.html
release: brazil
product: Usage Insights
classification: usage-insights
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Usage Insights reference, Access analytics overlay, Using Usage Insights, Usage Insights, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Duration calculations

Durations in Usage Insights have specific calculations. Review these equations to understand the average duration per page and percentage time on site values.

## Average duration per page

The average duration per page is calculated as the sum of the duration on a page divided by the count of impressions on that page minus the count of exits from that page.

For example, there are 10 appearances of the Dashboard Overview within the specified date range. They spend a total of 720 seconds on the page. On four of these appearances, the Dashboard Overview ended the session without interaction on the page. Therefore, the calculation for average duration is 720 / 10 - 4 = 120 seconds.

## Percentage time on site

The percentage time on site is calculated as the sum of duration on a page divided by the sum of all page durations multiplied by 100.

For example, the Service Portal application contains three pages tracked by Usage Insights: Home, Knowledge, and Request. The total time spent on the Home page in the specified date range is 900 seconds; on the Knowledge page, 300 seconds; on the Request page, 300 seconds. The percentage time on the Home page is calculated as \(900 / 900 + 300 + 300\) \* 100 = 60%

**Parent Topic:**[Usage Insights reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/usage-insights/user-experience-analytics-reference.md)

