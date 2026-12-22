---
title: Data Relationships Framework properties form
description: Use the Data Relationships Framework properties form to configure the relationship properties for Data Relationships Framework APIs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/data-rel-framework-properties-form.html
release: brazil
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure the properties, Data Relationships Framework, Reference, Business Continuity Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Data Relationships Framework properties form

Use the Data Relationships Framework properties form to configure the relationship properties for Data Relationships Framework APIs.

## Data Relationships Framework properties form

<table id="table_wmt_yzg_rzb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

The logging level for Data Relationships Framework

</td><td>

Logging level for the Data Relationships Framework. Available options are:-   **Debug**
-   **Info**
-   **Warn**
-   **Error**

 The default value is Warn.

</td></tr><tr><td>

Maximum number of nodes to be processed

</td><td>

Maximum number of nodes to be processed when the Data Relationships Framework API is called.

 The default value is 10,000. For example, when the API is called, it displays the results for a maximum 10,000 nodes.

 The system property is **sn\_grc\_rel\_config.max\_nodes**. A **Maximum number of nodes** value set on the main node configuration overrides this property.

</td></tr><tr><td>

Maximum number of levels to be processed

</td><td>

Maximum number of levels to be processed when the Data Relationships Framework API is called.

 The default value is 5. For example, when the API is called, it processes maximum 5 levels of the relationships and does not go deeper than 5 levels.

 The system property is **sn\_grc\_rel\_config.max\_levels**. A **Maximum number of levels** value set on the main node configuration overrides this property.

</td></tr></tbody>
</table>**Parent Topic:**[Configure the properties for the Data Relationships Framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/configure-properties-for-data-rel-framework.md)

