---
title: Alert grouping types and creation methods
description: Explore different alert grouping types, understand their descriptions, and learn about their creation methods to enhance problem identification and streamline alert management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/event-management/Alert-Groups.html
release: australia
product: Event Management
classification: event-management
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 6
breadcrumb: [Alert grouping, Configure, Event Management, ITOM AIOps, IT Operations Management]
---

# Alert grouping types and creation methods

Explore different alert grouping types, understand their descriptions, and learn about their creation methods to enhance problem identification and streamline alert management.

## Viewing and managing alert groups

Navigate to **Event Management** &gt; **All Alerts** to view all alert groups. The icon in the **Group** column denotes the alert group type, while alerts not associated with any group have no entry in the **Group** column. Double-click the **Group** column to open the Grouped Alerts dialog, where you can view all alerts in the group and manually add or remove alerts.

**Note:** An alert can belong to only one alert group at a time.

## Types of alert grouping

<table id="table_xwj_spx_3dc"><thead><tr><th>

Type

</th><th>

Icon

</th><th>

Description

</th><th>

How alerts are grouped

</th><th>

Additional information

</th></tr></thead><tbody><tr><td>

Log Analytics

</td><td>

L

</td><td>

Log Analytics groups are formed when the system identifies multiple related Log Analytics alerts, grouping them based on their significant connections.

</td><td>

Created as part of log analytics event processing.

</td><td>

[Kinds of Health Log Analytics alerts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/health-log-analytics/hla-op-log-analytics-alert-types.md)

</td></tr><tr><td>

Rule-based

</td><td>

R

</td><td>

Rule-based groups consist of related alerts that are organized based on compliance with alert correlation rules, which determine how alerts are grouped according to their relationships.

</td><td>

A business rule \(Calculate correlation rule\) on the em\_alert table evaluates the alert correlation rules when an alert is opened or reopened. Turn rule-based correlation on or off with evt\_mgmt.enable\_alert\_correlation.

</td><td>

-   [Rule-based alert grouping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/c_EMEventCorrelationRules.md)
-   [Create an alert correlation rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/t_EMConfigureAnEventCorrelationRule.md)

</td></tr><tr><td>

Automated

</td><td>

A

</td><td>

Automated groups are formed by alert aggregation and include a virtual alert as the primary alert of the group. An Aggregated automated group is created when two or more alerts share the same CI type and metric name.

</td><td>

The scheduled job groups alerts by patterns learned from historical alerts. Enable it with sa\_analytics.specific\_patterns\_enabled or sa\_analytics.generalized\_patterns\_enabled.

</td><td>

[Automated alert grouping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/c_SACorrelatedAlertGroups.md)

</td></tr><tr><td>

CMDB

</td><td>

C

</td><td>

CMDB groups are formed based on CI relationships in the CMDB, specifically for CIs that are not included in rule-based or automated groups.

</td><td>

The scheduled job groups alerts by CI relationships in the CMDB. Turn it on or off with sa\_analytics.agg.query\_cmdb\_correlation\_enabled.

</td><td>

[CMDB based alert grouping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/cmdb-alert-groups.md)

</td></tr><tr><td>

Network traffic based

</td><td>

N

</td><td>

Network traffic alert groups are formed by analyzing network traffic connections between processes across hosts. This method leverages service candidates identified through ML Service Mapping to group alerts related to network traffic issues.

</td><td>

The scheduled job groups alerts by network connections between processes. Turn it on or off with sa\_analytics.agg.query\_network\_traffic\_correlation\_enabled.

</td><td>

[Network traffic based alert grouping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/network-traffic-correlation-grouping.md)

</td></tr><tr><td>

Text

</td><td>

T

</td><td>

Text groups are formed by grouping alerts based on similar text from frequently used words in following fields.-   Description
-   Metric Name
-   CI Class

</td><td>

The scheduled job groups alerts by text similarity. Turn it on or off with sa\_analytics.text\_based\_group\_enabled. An active clustering solution is required.

</td><td>

[Text-based alert grouping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/text-based-alert-groups.md)

</td></tr><tr><td>

Tag Cluster

</td><td>

Tag

</td><td>

Tag Cluster groups are formed by grouping alerts according to user-defined tag-based alert clustering definitions.

</td><td>

The scheduled job evaluates the active tag-based alert clustering definitions. Where this logic runs depends on sa\_analytics.agg.tag\_based\_clustering\_from\_agg\_job.

</td><td>

[Tag cluster alert grouping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/alert-clustering-tag-definitions-concept.md)

</td></tr><tr><td>

Mixed

</td><td>

TBD

</td><td>

Mixed groups combine multiple grouping strategies, currently CMDB-based and tag-based grouping, into a single group.

</td><td>

The scheduled job runs the MIXED logic, which combines CMDB-based and tag-based strategies. The position of this logic in the evaluation order is set by sa\_analytics.agg.query.group\_logic\_order.

</td><td>

[Mixed alert grouping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/unified-grouping.md)

</td></tr><tr><td>

Manual

</td><td>

M

</td><td>

Alerts grouped manually by users to organize related issues.

</td><td>

Created manually by the user.

</td><td>

[Manual alert grouping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/t_SAAddAlertCorrelatedAlertGrp.md)

</td></tr></tbody>
</table>For information on scheduled jobs and parameters, refer to [Scheduled jobs and parameters for alert grouping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/alert-grp-jobs-parameters.md). For detailed information on configuring alert correlation logic order, see [Configure alert correlation logic order](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/configure-alert-correlation-logic-order.md).

## Alert hierarchy in a group

Every alert group has one parent alert and its member alerts. An alert belongs to only one group at a time, so it has only one parent. The parent depends on the grouping type.

-   Manual and Log Analytics groups: One of the member alerts is the parent.
-   Rule-based groups: One of the member alerts is the parent. If an advanced rule generates virtual alerts, a virtual alert is the parent instead.
-   Automated, CMDB, Text, Tag Cluster, and Network traffic groups: A virtual alert, also called a group alert, is the parent.
-   Mixed groups: A virtual alert, also called a group alert, is the parent.

The parent is chosen as follows.

-   Virtual alert parent: The main alert of the group, also called the primary alert, is the alert with the highest severity. When severities are equal, the alert with the earliest initial event generation time is chosen.
-   Rule-based group: Alerts that match the Primary Alert filter of the rule can be the parent. When two alerts fit both the primary and secondary filters, the oldest alert becomes the parent.

In rule-based groups, the Role in Group field on an alert shows its role in the group. For the field values, group closure behavior, and the properties that influence grouping, see [Factors that influence alert grouping behavior](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/alert-grouping-factors.md).

## Order in which grouping types are applied

Rule-based grouping runs when an alert is opened or reopened, usually before the scheduled job evaluates the alert. The scheduled job applies its grouping logics in the order set by sa\_analytics.agg.query.group\_logic\_order.

By default, the scheduled job skips alerts that already belong to a group \(sa\_analytics.agg.ignore\_secondary\_alerts\_for\_grouping\). An alert that one grouping type has grouped is therefore not regrouped by a later type. For the default order and how to change it, see [Configure alert correlation logic order](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/configure-alert-correlation-logic-order.md).

