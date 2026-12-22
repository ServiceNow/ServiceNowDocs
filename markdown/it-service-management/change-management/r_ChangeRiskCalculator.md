---
title: Risk Calculator property
description: The Change Management- Risk Calculator plugin enables dynamic calculations of the risk and impact of a change. The administrator specifies how and when risk and impact rules are applied.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/change-management/r\_ChangeRiskCalculator.html
release: brazil
product: Change Management
classification: change-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Risk conditions and calculation, Analyze change request risk and impact, Reference, Change Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Risk Calculator property

The Change Management- Risk Calculator plugin enables dynamic calculations of the risk and impact of a change. The administrator specifies how and when risk and impact rules are applied.

The Change Management- Risk Calculator plugin bundles some risk calculations using configuration item \(CI\) attributes and time measures.

A change management system property determines the risk calculation method. In **Change** &gt; **Administration** &gt; **Risk Properties**, the administrator selects one of the following methods.

<table id="table_dyk_swl_wy"><thead><tr><th>

Option

</th><th>

Description

</th></tr></thead><tbody><tr><td>

UI Action

</td><td>

Enables users to select the **Calculate Risk** related link to check condition rules on demand.This UI action applies matching conditions according to their order. Each time a rule is applied, an alert is displayed confirming the new values for risk and impact.

 The **Calculate Risk** related link appears on the Change Request form only if the following statements are true.

-   There are risk and impact conditions that apply to the current change record.
-   The user has the admin or the itil role.

</td></tr><tr><td>

Business Rule

</td><td>

Enables conditions to be evaluated and applied dynamically through a business rule on the Change Request table.The conditions are evaluated before a change request record is inserted or updated.

 Users with the admin or the itil role or both can execute this business rule.

 **Note:** This option uses the **Calculate Risk** business rule on the change\_request table. The **Run Risk Calculation** business rule from earlier releases is deprecated and isn't installed on new instances. For the current risk assessment method, see [Risk assessment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/change-management/c_RskAsmtCalc.md).

</td></tr><tr><td>

None

</td><td>

Disables the processing of risk and impact rules.

</td></tr></tbody>
</table>## Verify the risk calculation setup

If risk isn't calculated as expected, check the following items:

-   The risk calculation method selected in **Change** &gt; **Administration** &gt; **Risk Properties**.
-   The **Calculate Risk** business rule is active when you use the Business Rule method.
-   At least one risk and impact condition applies to the change request.
-   No risk assessment is attached to the change request, because an attached risk assessment suppresses the business rule.

**Parent Topic:**[Risk conditions and calculation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/change-management/change-risk-assess-detect-conflict.md)

**Related topics**  


[Add or modify risk and impact conditions]()

