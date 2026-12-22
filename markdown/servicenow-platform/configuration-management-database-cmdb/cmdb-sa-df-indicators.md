---
title: Indicators used in the CMDB success advisor for Data Foundations dashboard
description: Indicators enable viewing of high-level metrics that highlight data quality, completeness, and integration coverage issues across principal classes and configuration items \(CIs\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/configuration-management-database-cmdb/cmdb-sa-df-indicators.html
release: brazil
product: Configuration Management Database \(CMDB\)
classification: configuration-management-database-cmdb
topic_type: reference
last_updated: "2026-11-10"
reading_time_minutes: 3
keywords: [Data Foundations advisor dashboard indicators, DF CIs missing name location managed by group, principal class data quality indicators, DF Duplicate CIs, CIs not updated indicators]
breadcrumb: [Use Data Foundations advisor, CMDB success advisor, Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Indicators used in the CMDB success advisor for Data Foundations dashboard

Indicators enable viewing of high-level metrics that highlight data quality, completeness, and integration coverage issues across principal classes and configuration items \(CIs\).

## CIs included in the indicator counts

Every indicator except DF CI staleness review counts a CI only when both of the following conditions are true:

-   The **Operational status** field of the CI is set to Operational.
-   The class of the CI is a principal class in the dashboard scope.

The conditions in the entry for an indicator apply in addition to these two conditions.

## CMDB success advisor for Data Foundations dashboard indicators

-   **DF CIs by principal class**

    Total number of CI records across principal classes, measured daily and grouped by CI class and data integration source.

-   **DF CIs by discovery source**

    Total number of CI records from principal classes, measured daily and grouped by the discovery source populating each CI.Each CI is counted once, under the single value in its **Discovery source** field. A CI with data from several sources isn't counted for each source.

-   **DF CIs missing name**

    Total number of CI records from principal classes missing a name, measured daily, where the CI does not have a name specified.

-   **DF CIs missing location**

    Total number of CI records from principal classes missing a location, measured daily, where the CI does not have a location assigned.

-   **DF CIs missing managed by group**

    Total number of CI records from principal classes missing a managed by group, measured daily, where the CI does not have a managed by group assigned.The indicator checks only the **Managed by group** field. It doesn't use any other ownership field.

-   **DF Duplicate CIs**

    Total number of CI records within principal classes that have an open follow-on duplicate task, measured daily.The indicator doesn't detect duplicates itself. It counts a CI when the Duplicate Audit Result \[duplicate\_audit\_result\] table has a record for the CI with a follow-on task. The follow-on task in the Reconcile Duplicate Task \[reconcile\_duplicate\_task\] table must be in the Open, Work in Progress, or Pending state.On instances with many CIs, the list opened from the Duplicate CIs card shows CIs from one class only. The list shows the first class, in alphabetical order, that has duplicate CIs. Use the **Class** filter in the list to view CIs from another class. The card count includes duplicate CIs from all principal classes in the dashboard scope.

-   **DF CIs not updated in last 7 days**

    Total number of CI records from principal classes not updated in the last 7 days, measured daily, where the update timestamp is older than 7 days.

-   **DF CIs not updated in last 14 days**

    Total number of CI records from principal classes not updated in the last 14 days, measured daily, where the update timestamp is older than 14 days.

-   **DF CIs not updated in last 30 days**

    Total number of CI records from principal classes not updated in the last 30 days, measured daily, where the update timestamp is older than 30 days.

-   **DF CIs not updated in last 60 days**

    Total number of CI records from principal classes not updated in the last 60 days, measured daily, where the update timestamp is older than 60 days.

-   **DF CIs not updated in last 90 days**

    Total number of CI records from principal classes not updated in the last 90 days, measured daily, where the update timestamp is older than 90 days.

-   **DF CI staleness review**

    Total number of CI records, per principal class, that the staleness query API of the CMDB flags for staleness review, measured daily. Each principal class is counted separately, without its child classes. The count is collected instead of the DF CIs not updated indicators when the CMDB Staleness Agent is active on the instance.

    The CMDB Staleness Agent doesn't use this indicator. In each run, the agent selects the CIs of a CI class whose update timestamp is older than the number of days of staleness configured for that class. The agent skips CIs that meet the retirement definition of the class and CIs that have a value in the **Duplicate Of** field. The Stale CIs card and the agent calculate their counts separately.


