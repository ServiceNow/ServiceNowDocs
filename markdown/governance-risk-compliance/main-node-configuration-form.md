---
title: Main node configuration new record form
description: Use the Main node configuration new record form to create a main node configuration record in the Data Relationships Framework.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/main-node-configuration-form.html
release: brazil
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Create a main node configuration record, Data Relationships Framework, Reference, Business Continuity Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Main node configuration new record form

Use the Main node configuration new record form to create a main node configuration record in the Data Relationships Framework.

## Main node configuration new record form

<table id="table_mzj_qpq_4pb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the main node configuration record. For example, BCP.

</td></tr><tr><td>

Source

</td><td>

Source for the main node configuration record. Available options are:-   **BIA upstream dependency**
-   **BIA downstream dependencies**
-   **CMDB**
-   **Plan primary assets**
-   **Plan related assets**

</td></tr><tr><td>

Active

</td><td>

Option to indicate that the record is active.

</td></tr><tr><td>

Table

</td><td>

Table used to set up the relationship. For example, Plan \[sn\_bcp\_plan\].

</td></tr><tr><td>

Condition

</td><td>

Filter condition used to set up the relationship for the configuration record. For example, you can set the condition as **"Status in source" "is" "Valid"**.

</td></tr><tr><td>

Maximum number of nodes

</td><td>

Maximum number of nodes to be processed for the configuration record. The value must be 2 or greater. If you leave this field empty, the value of the Maximum number of nodes to be processed system property is used. The default value is 10,000.

</td></tr><tr><td>

Maximum number of levels

</td><td>

Maximum number of relationship levels to be processed for the configuration record. The value must be 2 or greater. If you leave this field empty, the value of the Maximum number of levels to be processed system property is used. The default value is 5.

</td></tr></tbody>
</table>**Parent Topic:**[Create a main node configuration record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/create-a-main-node-config-record.md)

