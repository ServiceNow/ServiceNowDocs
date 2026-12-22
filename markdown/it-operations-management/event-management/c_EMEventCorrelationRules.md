---
title: Rule-based alert grouping
description: Rule-based alert grouping is created by alert correlation rules. These rules enable you to manually classify alerts as primary or secondary and establish a relationship between them. Use alert correlation rules to group related alerts. The rule runs only for new alerts or alerts whose status changed from close/flapping to open/reopen.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/event-management/c\_EMEventCorrelationRules.html
release: australia
product: Event Management
classification: event-management
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 4
breadcrumb: [Alert grouping types and creation methods, Alert grouping, Configure, Event Management, ITOM AIOps, IT Operations Management]
---

# Rule-based alert grouping

Rule-based alert grouping is created by alert correlation rules. These rules enable you to manually classify alerts as primary or secondary and establish a relationship between them. Use alert correlation rules to group related alerts. The rule runs only for new alerts or alerts whose status changed from close/flapping to open/reopen.

Example: With rule-based alert grouping, secondary alerts for virtual machines or applications on the offline server are grouped under the primary alert for that server. You can view rule-based alert grouping in Express List of Service Operations Workspace \(ITOM\). For more information, see [Viewing links between alerts in rules-based alert groups](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/el-rule-based-link-view.md).

## Primary and secondary alerts

-   Primary alert: Identifies the root cause of an alert group and represents its secondary alerts.
-   Secondary alert: Relates to the same issue and is grouped under the primary alert. The purpose of secondary alerts is to determine which alerts to suppress, which reduces alert noise so you can focus on the primary alert.

## How primary and secondary alerts interact

In rule-based alert grouping, one of the real alerts is designated as the primary alert. Primary and secondary alert filter conditions specify which alerts are classified as primary and which as secondary. The filter criteria are applied to the Alert \[em\_alert\] table.

In this alert grouping, both primary and secondary alerts are visible but secondary alerts are grouped under the primary alert. The property **Keep the secondary alert open even when primary closed. for manual or rule based** **evt\_mgmt.rule\_based\_manual\_closure** controls whether secondary alerts remain open or are closed when the primary alert is closed.

If the property is cleared \(No\), closing the primary alert dissolves the grouping and also closes the secondary alerts. If the property is selected \(Yes\), closing the primary alert dissolves the grouping, and the secondary alerts remain open as standalone alerts.

The following list describes how other changes to alerts affect an existing rule-based group:

-   Secondary alert closes: The alert is removed from the group. If no secondary alerts remain, the group is deleted and the primary alert remains open as a standalone alert.
-   Clear event: A clear event closes only the alert that it matches. If the matched alert is a secondary alert, only that alert leaves the group and the primary alert and the other secondary alerts are not affected. If the matched alert is the primary alert, the group is handled as described for a closed primary alert.
-   Alert reopens: The reopened alert is evaluated again by the alert correlation rules and is grouped again if it matches the rule filter criteria.

## Alert hierarchy

Only one level of secondary alerts is permitted. In situations where a secondary alert has its own secondary alert, the Event Management application flattens the hierarchy to preserve only two levels.

For example, assume alert A is the primary alert and alert B is the secondary alert. If alert C becomes a secondary alert of alert B, the hierarchy is flattened so that A remains primary and B and C become sibling secondary alerts.

As another example, assume that there are three correlation rules that produce the following results:

-   Rule 1 \(with an Order value of 1\): B becomes a primary alert for A.
-   Rule 2 \(with an Order value of 2\): A becomes a primary alert for C and D.
-   Rule 3 \(with an Order value of 3\): E becomes a primary alert for A.

When alerts B, C, D, and E are triggered, they all appear in the alert list separately because there are no correlations between them.

When alert A is triggered:

1.  Rule 1 makes A a secondary alert under alert B.
2.  Rule 2 makes C and D secondary alerts under A; the hierarchy is flattened so that A, C, and D become secondary alerts under primary alert B.
3.  Rule 3 is not applied because multiple parents are not allowed—A already has B as its primary.

If all alerts are triggered, only B appears as the primary alert for A, D, and C, while E remains a standalone alert.

-   **[Create an alert correlation rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/t_EMConfigureAnEventCorrelationRule.md)**  
Create an alert correlation rule to designate primary and secondary alerts. The primary alert is identified as the root cause of the alert group and the secondary alerts are grouped under the primary alert.

**Parent Topic:**[Event Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/c_EM.md)

