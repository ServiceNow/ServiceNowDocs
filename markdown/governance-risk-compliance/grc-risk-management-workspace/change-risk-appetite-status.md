---
title: Change a risk appetite status
description: Change the default name, color, and icon that appear for the risk appetite status in the Advanced Risk application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-risk-management-workspace/change-risk-appetite-status.html
release: brazil
product: GRC: Risk Management Workspace
classification: grc-risk-management-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Risk appetite setup, Configure, Risk Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Change a risk appetite status

Change the default name, color, and icon that appear for the risk appetite status in the Advanced Risk application.

## Before you begin

Role required: sn\_risk.admin

## About this task

Use the risk appetite status to define the final risk status of the entities, risks, and risk statements that are based on the defined risk appetite. The appetite status helps you to monitor the risk and to define further actions to bring the risk within the appetite.

The risk appetite statuses that are shipped by default are as follows:

-   **Outside appetite**
-   **Outside tolerance**
-   **Within appetite**

A status is computed for the qualitative and quantitative risk values. Each is compared with the risk appetite and, for a two-point scale, the risk tolerance. The overall status is the most severe of the two: Outside tolerance, then Outside appetite, then Within appetite.

**Note:** A risk appetite status can't be deleted but can be retired or created. When you create a risk appetite status, customization of the application is required to enable it for status computation.

## Procedure

1.  Navigate to **All** &gt; **Advanced Risk Assessment** &gt; **Administration** &gt; **Risk Appetite Status**.

2.  Open the risk appetite status that you want to change.

3.  On the form, fill in the fields.

<table id="table_aqy_k2x_rvb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the risk appetite status. For example, Outside appetite.

</td></tr><tr><td>

Color for risk appetite status

</td><td>

Color that appears for the risk appetite status.**Note:** To make this change on the workspace view for the risk, entity, and risk statement, you must perform some additional steps. For more information about these additional steps, see [KB0867184](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB1217775). You must log in to the Now Support to view the Knowledge Base articles.

</td></tr><tr><td>

Icon

</td><td>

Icon that appears for the risk appetite status.**Note:** To make this change on the workspace view for the risk, entity, and risk statement, you must perform some additional steps. For more information about these additional steps, see [KB0867184](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB1217775). You must log in to the Now Support to view the Knowledge Base articles.

</td></tr></tbody>
</table>4.  Select **Submit**.


**Parent Topic:**[Risk appetite setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/risk-appetite-setup.md)

