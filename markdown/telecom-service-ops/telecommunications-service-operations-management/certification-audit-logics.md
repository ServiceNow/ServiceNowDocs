---
title: Certification audit logic
description: The certification audit creates a certified or failed audit result for each CI relationship record that matches the audit selection conditions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/telecom-service-ops/telecommunications-service-operations-management/certification-audit-logics.html
release: brazil
product: Telecommunications Service Operations Management
classification: telecommunications-service-operations-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Identify and reconcile discrepancies, Telecom Visibility, Explore, Telecommunications Service Operations Management]
---

# Certification audit logic

The certification audit creates a certified or failed audit result for each CI relationship record that matches the audit selection conditions.

The result's state can be certified or failed. A follow-on task is created for each failed audit result record.

## Initial certification audit run

The initial run validates specific CMDB tables for anomalies.

The Service Operation CMDB Compliance Audit runs on the CI Relationship \[cmdb\_rel\_ci\] table, but only on records that match the following conditions:

-   Parent and child CI classes are supported classes, including the following extended tables:

    slot \(cmdb\_ci\_container\_slot\), subslot \(cmdb\_ci\_container\_subslot\), card \(cmdb\_ci\_interface\_card\), interface \(cmdb\_ci\_ni\_interface\), telco equipment \(cmdb\_ci\_ni\_telco\_equipment\), IP switch \(cmdb\_ci\_ip\_switch\), and IP router \(cmdb\_ci\_ip\_router\).

    **Note:** You can configure the supported classes in the **sn\_tsom\_core.audit.\*** system properties.

-   Parent or child is created or updated by Discovery \(discovery\_source = SG-Altiplano, ServiceNow\). The audit uses its own filter, which applies to equipment CIs. The default filter is `discovery_source CONTAINS TSOM`.
-   Parent and child life-cycle stage is Operational.
-   The CI relationship type is Contains::Contained by.

    **Note:** You can configure the relationship type in the **sn\_tsom\_core.audit.relationship\_types** system property.


## Subsequent certification audit runs

Subsequent runs use the same matching conditions as the initial run, with one additional condition.

The audit runs when the **Updated** timestamp is later than the **Last run** date in the Telecom Discrepancy Audit. The timestamp can be from the CI Relationship table, the parent CI, or the child CIs. This indicates a change since the last audit.

