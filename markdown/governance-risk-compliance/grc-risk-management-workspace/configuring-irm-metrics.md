---
title: Configuring metrics
description: You can configure GRC: Metrics to meet the needs of your organization.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-risk-management-workspace/configuring-irm-metrics.html
release: brazil
product: GRC: Risk Management Workspace
classification: grc-risk-management-workspace
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [GRC: Metrics in Integrated Risk Management, Risk Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Configuring metrics

You can configure GRC: Metrics to meet the needs of your organization.

As a metrics administrator, you can do the following:

-   [Create a manual metric definition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/t_create-manual-metric-definition.md)
-   [Create a calculated metric definition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/t_create-composite-metric-definition.md)
-   [Create an automated metric definition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/t_create-metric-definition.md)
-   [Update a metric](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/t_update-a-metric.md)
-   [Create a metric unit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/t_create-a-unit.md)
-   [Create a metric](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/create-a-metric-risk.md)
-   [Create a threshold for a metric definition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/t_create-threshold-for-metrics.md)

To turn off the indicator modules in Advanced Risk Assessment, set the **Migrate to Metrics from Indicators** property \(sn\_risk\_advanced.migrate\_to\_metrics\_from\_indicators\) to true. The property is false by default. Setting it back to false turns the indicator modules on again. Only users with the sn\_risk.admin role can change this property.

-   **[Create a manual metric definition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/t_create-manual-metric-definition.md)**  
Create a manual metric definition to collect the data manually for a metric.
-   **[Create an assignment configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/create-assign-config-mmd-irm.md)**  
Create an assignment configuration for a manual metric definition to have data owners dynamically assigned to metrics.
-   **[Create an automated metric definition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/t_create-metric-definition.md)**  
Create an automated metric definition to collect the data for a metric. A metric definition specifies the method and key properties of the metric, such as the unit, direction, or nature of the metric.
-   **[Create a calculated metric definition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/t_create-composite-metric-definition.md)**  
Create a calculated metric definition by aggregating the automatic metric definition and the manual metric definition.
-   **[Formula building in a calculated metric definition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/formula-building-at-metric-definition-and-entity-level-irm.md)**  
In a calculated metric definition, you can create formulas to perform calculations for any data that you may require.
-   **[Update a metric definition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/t_update-automated-metric-definition.md)**  
Update an existing metric definition to collect the new metrics. You can associate new goals, targets, and entities with the metric definition.
-   **[Create a metric](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/create-a-metric-risk.md)**  
Create a metric to perform calculations on your data.
-   **[Create a metric unit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/t_create-a-unit.md)**  
Define the units in which the metric scores are displayed. The units can be numbers, percentages, currencies, quantities of time, or any other unit that you define. The commonly used units are provided by default.
-   **[Convert metric data to a different unit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/convert-md-irm.md)**  
Convert any metric data into a preferred reporting unit.
-   **[Update a metric](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/t_update-a-metric.md)**  
Update a metric to add goals, metric data, and targets. Associate citations to the metric.
-   **[Update a manually created metric](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/t_update-manual-metric.md)**  
Update a manually created manual metric to add goals, metric data, and targets. Associate citations to the metric.
-   **[Create a threshold for a metric definition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/t_create-threshold-for-metrics.md)**  
Evaluate the performance of your quantitative metric definition by defining a threshold for your metric definitions.
-   **[Copy thresholds](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/copy-thresholds-irm.md)**  
Copy existing thresholds to quickly create similar threshold configurations for the same metric or metric definition.
-   **[Customize threshold colors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/customize-threshold-colors-irm.md)**  
Customize the available threshold colors by enabling inactive colors in the Color dictionary.

**Parent Topic:**[Governance, Risk, and Compliance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/r_WhatIsGRC.md)

