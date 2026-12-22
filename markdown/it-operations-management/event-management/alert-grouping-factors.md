---
title: Factors that influence alert grouping behavior
description: Settings, properties, and alert conditions determine how Event Management groups alerts by correlation rules, tag-based clustering, and autonomous grouping.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/event-management/alert-grouping-factors.html
release: australia
product: Event Management
classification: event-management
topic_type: reference
last_updated: "2026-11-11"
reading_time_minutes: 15
breadcrumb: [Alert automation in SOW for ITOM, Configure, Event Management, ITOM AIOps, IT Operations Management]
---

# Factors that influence alert grouping behavior

Settings, properties, and alert conditions determine how Event Management groups alerts by correlation rules, tag-based clustering, and autonomous grouping.

## Grouping methods and triggers

Alert grouping behavior depends first on which grouping method acts on an alert. Each method has its own trigger and its own controls.

The properties named in this topic are system properties. To find and set a property, navigate to **All** &gt; **System Properties** &gt; **All Properties** and search for the property name. Several grouping properties are also available on the **Alert Correlation Properties** page, which you open from **All** &gt; **Event Management** &gt; **Administration** &gt; **Alert Correlation Properties**.

<table id="table_methods"><thead><tr><th>

Method

</th><th>

How it works

</th></tr></thead><tbody><tr><td>

Alert correlation rules \(rule-based\)

</td><td>

A rule evaluation runs when an alert is opened or reopened, and when it is closed so that the group can be updated.

 Main controls: the alert correlation rules and their order, which you set in **All** &gt; **Event Management** &gt; **Rules** &gt; **Alert Correlation Rules**. Global switches **evt\_mgmt.enable\_alert\_correlation** and **evt\_mgmt.disable\_all\_correlation\_job**.

</td></tr><tr><td>

Tag-based alert clustering

</td><td>

The alert grouping job evaluates the active tag-based definitions. If **sa\_analytics.agg.tag\_based\_clustering\_from\_agg\_job** is set to false, the linked correlation rules with the origin Tag Based Alert Clustering Engine run in the rule evaluation instead.

 Main controls: the tag-based definitions, their order, and their tags, which you set in **All** &gt; **Event Management** &gt; **Tag Based Alert Clustering Engine** on the **Alert Clustering Definitions** and **Alert Clustering Tags** pages.

</td></tr><tr><td>

Autonomous \(analytics\) grouping

</td><td>

The alert grouping job processes new alerts and tries each grouping logic in a fixed order.

 Main controls: **sa\_analytics.agg.query.group\_logic\_order**, the per-logic switches, and the alert exclusion filters. The properties are system properties. You set the alert exclusion filters in **All** &gt; **Event Management** &gt; **Administration** &gt; **Automatic Group Filter**.

</td></tr><tr><td>

Manual grouping

</td><td>

A user groups alerts or removes an alert from a group.

 Main controls: **evt\_mgmt.rule\_based\_manual\_closure**, which applies to manual groups in the same way as to rule-based groups. See the global properties table.

</td></tr></tbody>
</table>## Alert eligibility for grouping

Before any grouping logic is applied, the following factors determine whether an alert is eligible.

<table id="table_eligibility"><thead><tr><th>

Factor

</th><th>

Effect on grouping

</th></tr></thead><tbody><tr><td>

Alert state

</td><td>

Rule-based correlation only considers alerts in the Open or Reopen state as candidates. When an alert is closed \(or flapping\), it is removed from its group. Closed alerts are grouped only if **sa\_analytics.can\_group\_closed\_alerts** is true \(default false\).

</td></tr><tr><td>

Domain

</td><td>

When **sa\_analytics.agg.group\_alert\_with\_same\_domain\_only** is true \(default\), alerts are grouped only with alerts in the same domain.

</td></tr><tr><td>

Configuration item \(CI\)

</td><td>

A rule with the relationship type Same CI or Node requires a matching CI, or a matching node when the alert has no CI. Relationship types Primary is Parent and Primary is Child require the alert to have a CI. In the alert grouping job, alerts without a CI are grouped only if **sa\_analytics.enable\_no\_ci\_grouping** is true \(default false\).

</td></tr><tr><td>

Already grouped alerts

</td><td>

By default, the alert grouping job skips alerts that already belong to a group \(**sa\_analytics.agg.ignore\_secondary\_alerts\_for\_grouping**, default true\). With one parent per alert in effect, an alert that already has a primary alert is not paired again. When several primary alerts are found, only the oldest is kept.

</td></tr><tr><td>

Group alerts

</td><td>

Group alerts \(virtual alerts\) are not grouped under other alerts.

</td></tr><tr><td>

Group of groups

</td><td>

Alerts that are part of a group of groups are skipped by rule-based correlation.

</td></tr><tr><td>

Alert source type

</td><td>

Security alerts are excluded from the alert grouping job unless **sa\_analytics.agg.load\_security\_alerts** is true \(default false\).

</td></tr><tr><td>

Alert exclusion filters

</td><td>

Active records in the alert filter \[sa\_agg\_alert\_filter\] table restrict which grouping types an alert can join: automated, CMDB, text, or network traffic. Filters are enabled by **sa\_analytics.filtered\_alerts\_enabled** \(default true\).

</td></tr><tr><td>

Alert timing

</td><td>

The alert grouping job processes alerts created after the previous run and at least **sa\_analytics.agg.alert\_grouping.agg\_job\_delay\_from\_current\_time\_sec** seconds old \(default 5\), up to **sa\_analytics.alerts\_bulk\_limit** alerts per batch \(default 1000\).

</td></tr><tr><td>

Filter case sensitivity

</td><td>

Rule and definition filters are case-sensitive when **sa\_analytics.correlation\_case\_sensitive** is true \(default\).

</td></tr></tbody>
</table>## Alert correlation rule settings

Each field on an alert correlation rule affects which alerts are grouped. For the full form, see [Alert correlation rule form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/alert-correlation-rule-form.md).

<table id="table_rule_fields"><thead><tr><th>

Field

</th><th>

Effect on grouping

</th></tr></thead><tbody><tr><td>

Active

</td><td>

Only active rules are evaluated.

</td></tr><tr><td>

Order

</td><td>

Rules are evaluated in ascending order and then by name. Lower values are evaluated first.

 When more than one active rule matches the same alerts, the rule with the lowest order value groups them first. An alert can have only one parent, so a rule that is evaluated later does not group alerts that are already grouped. If rules overlap, review their order values and conditions to make sure that the intended rule is applied first.

</td></tr><tr><td>

Advanced

</td><td>

Cleared: The rule uses the primary alert filter, secondary alert filter, relationship type, and time difference. Selected: The rule uses a filter and a script that returns the primary and secondary alerts. Rules cannot be both.

</td></tr><tr><td>

Primary Alert

</td><td>

Alerts that match this filter can become the primary alert of a group. An alert that matches both the primary and the secondary filter can act as either. When both alerts fit both sides, the oldest alert becomes the primary alert \(**evt\_mgmt.alert\_correlation.distinguish\_alerts\_for\_inconsistent\_rules**, default true\).

</td></tr><tr><td>

Secondary Alert

</td><td>

Alerts that match this filter can be grouped under a primary alert.

</td></tr><tr><td>

Filter \(advanced\)

</td><td>

An alert must match this filter before the rule script runs.

</td></tr><tr><td>

Script \(advanced\)

</td><td>

Returns one primary alert and the secondary alerts. Alerts that are already secondary, closed, or in a different domain should not be returned as secondary alerts. Scripts run in global scope.

</td></tr><tr><td>

Time Difference In Minutes

</td><td>

Alerts are candidates only if their last remote time is within this many minutes, before or after, of the current alert. Default 60. The form limits the value to 0 through 1440.

</td></tr><tr><td>

Relationship Type

</td><td>

No Relationship: no CI constraint. Same CI or Node \(default\): Alerts must share the CI, or the node when there is no CI. Primary is Parent and Primary is Child: Alerts must have CIs linked by the selected Relationship \(one direct CMDB relationship of that type\).

</td></tr><tr><td>

Relationship

</td><td>

The CMDB relationship type used by the Primary is Parent and Primary is Child relationship types.

</td></tr><tr><td>

Rule Origin

</td><td>

Rules with the origin Tag Based Alert Clustering Engine are skipped by the rule evaluation while **sa\_analytics.agg.tag\_based\_clustering\_from\_agg\_job** is true \(default\).

</td></tr><tr><td>

Generate Virtual Alerts

</td><td>

Advanced rules only. The group is represented by a group \(virtual\) alert. Only alerts not yet grouped are evaluated, and after an alert is grouped by such a rule, later rules are not evaluated for it.

</td></tr><tr><td>

Override group description, Custom description

</td><td>

These fields set the description of the group alert. The custom description is used only when the override is selected and the value is not the default "Group of alerts".

</td></tr><tr><td>

Domain

</td><td>

The domain that the rule belongs to.

</td></tr></tbody>
</table>These behaviors of rule evaluation also influence the result:

-   All active rules are evaluated for an alert, in order. Evaluation stops early only when a rule that generates virtual alerts has grouped the alert.
-   The grouping tree is two levels deep: An alert is either a primary alert or a secondary alert of one primary alert.
-   At most **evt\_mgmt.alert\_correlation.num** correlated alerts \(default 100000\) are processed for each rule.
-   If a rule takes longer than **evt\_mgmt.valid\_processing\_duration\_of\_correlation\_rule** seconds \(default 600\) to process an alert, it is deactivated and a warning is added to its description. The linked tag-based definition is also deactivated.
-   An error in one rule is logged and evaluation continues with the next rule.

## How the time frame is determined

Alert correlation rules and tag-based alert clustering both limit grouping by time, but they measure time from different alert fields. The field that is used depends on the grouping method and, for tag-based clustering, on a system property.

<table id="table_timeframe"><thead><tr><th>

Grouping method

</th><th>

Time frame setting

</th><th>

Default behavior

</th><th>

Effect of **sa\_analytics.agg.use\_initial\_remote\_time**

</th></tr></thead><tbody><tr><td>

Alert correlation rules

</td><td>

The **Time Difference In Minutes** field of the rule.

</td><td>

Candidate alerts are matched on the last remote time **Last event generation time**. An alert is a candidate if its last remote time is within the time difference, before or after, of the last remote time of the current alert. The last remote time is updated each time the alert receives an event, so an alert can fall within the time frame even when its first event was received earlier.

</td><td>

None. The property does not apply to alert correlation rules.

</td></tr><tr><td>

Tag-based alert clustering

</td><td>

The **Clustering timeframe \(minutes\)** field of the definition.

</td><td>

By default, **sa\_analytics.agg.use\_initial\_remote\_time** is true. The time frame is measured between the initial remote time \(**Initial event generation time**\) of the alert and the start time of the group.

</td><td>

When the property is false, the last remote time \(**Last event generation time**\) of the alert is used instead.

</td></tr></tbody>
</table>**Note:** Advanced alert correlation rules do not use the **Time Difference In Minutes** field. Their scripts define how time is evaluated.

## Tag-based alert clustering settings

A definition groups alerts that share the same values for all of its tags. For the forms, see [Event Management tag-based alert grouping definition form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/tag-based-alert-clustering-definition-form.md) and [Event Management tag based alert clustering tag form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/tag-based-alert-clustering-tag-form.md).

<table id="table_tbac_def"><thead><tr><th>

Field

</th><th>

Effect on grouping

</th></tr></thead><tbody><tr><td>

Active, Order

</td><td>

Only active definitions are evaluated, in ascending order. The default order is 1000.

</td></tr><tr><td>

Filter

</td><td>

An alert must match this filter to be considered. An empty filter matches all alerts.

</td></tr><tr><td>

Clustering timeframe \(minutes\)

</td><td>

The maximum time between the start of a group and a new alert. Default 60. Must be a non-negative number no greater than 1440.

</td></tr><tr><td>

Compared alerts limit

</td><td>

The maximum number of alerts that are queried and compared for each new alert. Default 1000. Must be greater than 0; values above 1000 might affect performance.

</td></tr><tr><td>

Grouping method

</td><td>

Tags \(default\), CMDB, Log Analytics \(HLA\), or Mixed. The method sets the type of group that is created.

</td></tr><tr><td>

CMDB active, HLA active

</td><td>

These settings add CMDB-relationship matching or log analytics matching. Every strategy that applies to the definition must match for an alert to join the group.

</td></tr><tr><td>

Use service relationships, Services list

</td><td>

Service-based grouping. The group and the alert must share the same service. When a services list is set, only the listed services are eligible.

</td></tr><tr><td>

Minimum alerts required

</td><td>

The number of alerts needed to form a group. Default 2.

</td></tr><tr><td>

Seed alert filter

</td><td>

Alerts that match this filter can start a group.

</td></tr><tr><td>

Assignment group

</td><td>

When **sa\_analytics.agg.group\_tbac\_by\_assignment\_group** is true \(default\), a definition without an assignment group applies to all alerts. A definition with one applies only to alerts with the same assignment group. With **sa\_analytics.agg.group\_alert\_global\_team\_first** true \(default\), global definitions are preferred.

</td></tr><tr><td>

Domain

</td><td>

Alerts group only within the same domain when **sa\_analytics.agg.group\_alert\_with\_same\_domain\_only** is true.

</td></tr></tbody>
</table><table id="table_tbac_tags"><thead><tr><th>

Setting

</th><th>

Effect on grouping

</th></tr></thead><tbody><tr><td>

Source

</td><td>

Where the tag value comes from: an alert field, an alert tag, an additional information key, a CI field, or a CI key value.

</td></tr><tr><td>

Match method

</td><td>

Exact: Values must be equal. Fuzzy: Values must be similar to the configured similarity. Pattern: Values must match the configured pattern.

</td></tr><tr><td>

Missing values

</td><td>

An alert joins a group only if every tag of the definition has a non-empty value on both the first alert of the group and the new alert. If any tag value is missing on the alert, the definition does not apply to that alert.

</td></tr><tr><td>

Tags per definition

</td><td>

A definition can have up to 10 tags by default \(**sn\_em\_tbac.max\_tags\_per\_definition**\).

</td></tr><tr><td>

Excluded fields

</td><td>

Some alert fields cannot be used as tags. You can exclude more with **sn\_em\_tbac.tag\_excluded\_alert\_fields** and **sn\_em\_tbac.tag\_excluded\_cmdb\_ci\_fields**.

</td></tr></tbody>
</table>## Autonomous grouping settings

The alert grouping job applies grouping logic to each alert in a fixed order. The default order is MIXED, NETWORK\_TRAFFIC, PATTERN, GENERALIZED\_PATTERNS, TEXTBASE. An alert grouped by one logic is not processed by the later logics.

<table id="table_autonomous"><thead><tr><th>

Property

</th><th>

Effect on grouping

</th></tr></thead><tbody><tr><td>

Group logic order

 **sa\_analytics.agg.query.group\_logic\_order**

</td><td>

Sets which logics run and in which order.

 On upgraded instances, the upgrade replaces TAG\_BASED with MIXED in the existing value.

</td></tr><tr><td>

Grouping job enabled

 **sa\_analytics.query\_job\_enabled**

</td><td>

Turns the alert grouping \(query\) job on or off. Default true.

</td></tr><tr><td>

Learner enabled

 **sa\_analytics.aggregation\_enabled**

</td><td>

Turns on the analysis of historical alerts to identify patterns. Default true.

</td></tr><tr><td>

CMDB correlation

 **sa\_analytics.agg.query\_cmdb\_correlation\_enabled**

</td><td>

Turns CMDB-based grouping on or off. Default true. See [CMDB alert grouping — properties and functionality](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/cmdb-alert-group-properties.md) for the related walker properties.

</td></tr><tr><td>

Network traffic correlation

 **sa\_analytics.agg.query\_network\_traffic\_correlation\_enabled**

</td><td>

Turns network traffic grouping on or off. Default true.

</td></tr><tr><td>

Specific patterns

 **sa\_analytics.specific\_patterns\_enabled**

</td><td>

Turns pattern-based grouping on or off. Default false.

</td></tr><tr><td>

Generalized patterns

 **sa\_analytics.generalized\_patterns\_enabled**

</td><td>

Turns generalized pattern grouping on or off. Default false.

</td></tr><tr><td>

Text-based grouping

 **sa\_analytics.text\_based\_group\_enabled**

</td><td>

Turns text-based \(machine learning\) grouping on or off. It requires an active clustering solution, named by **sa\_analytics.ml.solution\_name**.

</td></tr><tr><td>

Text cluster rank threshold

 **sa\_analytics.alert\_grouping\_tb\_rank\_threshold**

</td><td>

Default 0.3. Threshold for accepting an alert into a text cluster when Unified Grouping is off.

</td></tr><tr><td>

Text cluster quality threshold

 **sa\_analytics.alert\_grouping\_tb\_cluster\_quality\_threshold**

</td><td>

Default 70. Threshold for accepting a cluster when Unified Grouping is off.

</td></tr><tr><td>

Unified Grouping

 **sa\_analytics.ug\_enabled**

</td><td>

Default false. When true, the cluster is obtained from a predictor script instead of the thresholds.

</td></tr><tr><td>

Tag-based logic from the grouping job

 **sa\_analytics.agg.tag\_based\_clustering\_from\_agg\_job**

</td><td>

Default true. When false, tag-based clustering runs through its linked correlation rules.

</td></tr><tr><td>

Use mixed or tag-based logic

 **sa\_analytics.use\_tag\_based\_grouping**

</td><td>

Default false. When true, the tag-based logic is used for tag-based and mixed grouping instead of the mixed logic.

</td></tr></tbody>
</table>Pattern analysis and group lifetime are tuned with further properties such as the learner window and the maximum group lifetime. For a list, see [Scheduled jobs and parameters for alert grouping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/alert-grp-jobs-parameters.md).

## Global properties

<table id="table_global"><thead><tr><th>

Property

</th><th>

Effect on grouping

</th></tr></thead><tbody><tr><td>

**evt\_mgmt.disable\_all\_correlation\_job**

 Default: false

</td><td>

When set to anything other than false, rule-based correlation is skipped entirely.

</td></tr><tr><td>

**evt\_mgmt.enable\_alert\_correlation**

 Default: true

</td><td>

Turns rule-based correlation on opened and reopened alerts on or off.

</td></tr><tr><td>

**evt\_mgmt.enable\_virtual\_alerts\_for\_rules\_based\_groups**

 Default: true

</td><td>

Allows rules to represent groups with a group alert.

</td></tr><tr><td>

**evt\_mgmt.alert\_correlation.num**

 Default: 100000

</td><td>

Maximum number of correlated alerts processed per rule.

</td></tr><tr><td>

**evt\_mgmt.valid\_processing\_duration\_of\_correlation\_rule**

 Default: 600 seconds

</td><td>

Rules that take longer are deactivated.

</td></tr><tr><td>

**evt\_mgmt.rule\_based\_manual\_closure**

 Default: false

</td><td>

When true, secondary alerts of rule-based and manual groups stay open when the primary alert closes. When false, they are closed.

</td></tr><tr><td>

**sa\_analytics.correlation\_case\_sensitive**

 Default: true

</td><td>

Case sensitivity of rule and definition filters.

</td></tr><tr><td>

**sa\_analytics.can\_group\_closed\_alerts**

 Default: false

</td><td>

Allows closed alerts to be grouped.

</td></tr><tr><td>

**sa\_analytics.agg.group\_alert\_with\_same\_domain\_only**

 Default: true

</td><td>

Restricts grouping to alerts in the same domain.

</td></tr><tr><td>

**sa\_analytics.agg.ignore\_secondary\_alerts\_for\_grouping**

 Default: true

</td><td>

The grouping job skips alerts that already belong to a group.

</td></tr><tr><td>

**sa\_analytics.agg.group\_alert\_with\_same\_assignment\_group\_only**

 Default: false

</td><td>

Groups only alerts that have the same assignment group.

</td></tr><tr><td>

**sa\_analytics.agg.group\_tbac\_by\_assignment\_group**

 Default: true

</td><td>

Applies tag-based definitions by assignment group.

</td></tr><tr><td>

**sa\_analytics.agg.group\_alert\_global\_team\_first**

 Default: true

</td><td>

Prefers tag-based definitions that have no assignment group.

</td></tr><tr><td>

**sa\_analytics.enable\_no\_ci\_grouping**

 Default: false

</td><td>

Allows grouping of alerts that have no CI.

</td></tr><tr><td>

**sa\_analytics.agg.load\_security\_alerts**

 Default: false

</td><td>

Includes security alerts in the grouping job.

</td></tr><tr><td>

**sa\_analytics.filtered\_alerts\_enabled**

 Default: true

</td><td>

Applies the alert exclusion filters.

</td></tr><tr><td>

**sa\_analytics.alerts\_bulk\_limit**

 Default: 1000

</td><td>

Maximum number of alerts the grouping job processes per run.

</td></tr><tr><td>

**sa\_analytics.agg.alert\_grouping.num\_of\_jobs**

 Default: 1

</td><td>

Number of grouping jobs that alerts are distributed across.

</td></tr><tr><td>

**evt\_mgmt.close\_groups\_with\_only\_ok\_severity**

 Default: false

</td><td>

Closes a group when only alerts with OK severity remain.

</td></tr><tr><td>

**evt\_mgmt.copy\_assignment\_group\_enabled**

 Default: true

</td><td>

The group alert takes the assignment group of its main alert.

</td></tr><tr><td>

**evt\_mgmt.va\_do\_not\_copy\_alert\_state\_on\_update**

 Default: true

</td><td>

The group alert state is not copied from the main alert, except on reopen.

</td></tr><tr><td>

**evt\_mgmt.virtual\_alert\_use\_closed\_if\_none\_open**

 Default: true

</td><td>

The group alert uses a closed alert as its main alert when no open alerts remain.

</td></tr></tbody>
</table>## Effect of alert changes on existing groups

-   Primary alert closes: For rule-based and manual groups, the group is deleted and the secondary alerts are closed, unless **evt\_mgmt.rule\_based\_manual\_closure** is true. For groups with a group alert, the group is kept and the group alert is updated.
-   Secondary alert closes: The alert is removed from the group. A group left empty is deleted, and root cause is recalculated.
-   Group has no active alerts: The group alert is closed and the group is deactivated.
-   Alert reopens: The alert is evaluated again for grouping, and the group alert is reopened if its main alert is reopened.
-   Group alert main alert: The group alert follows the main alert, which is selected by severity and then by the earliest initial remote time. Root cause alerts are preferred and maintenance alerts are skipped as candidates.
-   Alert removed from a group manually: If the alert has no group but still has a non-group parent, the parent is cleared when correlation next runs.

## Alert fields that show grouping status

When an alert correlation rule groups alerts, the platform updates the **Parent**, **Group**, and **Role in Group** fields on the alert \[em\_alert\] records. The values depend on the role of each alert.

<table id="table_grouping_fields"><thead><tr><th>

Alert

</th><th>

Parent

</th><th>

Role in Group

</th></tr></thead><tbody><tr><td>

Primary alert

</td><td>

Empty

</td><td>

Primary

</td></tr><tr><td>

Secondary alert

</td><td>

The primary alert

</td><td>

Secondary

</td></tr><tr><td>

Ungrouped alert

</td><td>

Empty

</td><td>

Empty

</td></tr></tbody>
</table>Consider the following points when you use these fields:

-   Do not use an empty **Parent** field alone to identify primary alerts. Ungrouped alerts also have an empty **Parent**. To identify primary alerts, use **Role in Group** set to Primary together with the Group indicator.
-   The **Role in Group** field is stored in the **correlation\_group** field. While alerts are grouped, the value is 1 for a primary alert and 2 for a secondary alert. You can see these values in the alert history.
-   When the primary alert closes, the grouping is dissolved and the **correlation\_group** value is reset to 0 \(None\). A value of 0 on an alert that was grouped earlier is expected behavior and does not mean that the alert correlation rule is missing logic.
-   Trigger rules and alert correlation rules are separate mechanisms. Because of the processing timing, an empty **Parent** field is not a reliable condition for identifying only primary alerts in a Trigger rule.

## Related topics

-   [Alert correlation rule form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/alert-correlation-rule-form.md)
-   [Event Management tag-based alert grouping definition form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/tag-based-alert-clustering-definition-form.md)
-   [CMDB alert grouping — properties and functionality](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/cmdb-alert-group-properties.md)
-   [Mixed alert grouping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/unified-grouping.md)
-   [Manual alert grouping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/manual-alert-grouping.md)
-   [Text-based alert grouping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/text-based-alert-groups.md)

