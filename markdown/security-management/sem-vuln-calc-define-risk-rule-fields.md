---
title: Define fields and weights for the risk rule for Unified Security Exposure Management risk calculators
description: Customize risk rule parameters and weights to generate risk scores that reflect your organization's specific finding and asset data. By selecting relevant fields for the risk rule, you can create an effective risk scoring framework that meets your organization's unique needs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/sem-vuln-calc-define-risk-rule-fields.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 8
breadcrumb: [Configure rules to manage findings, Implement, Unified Security Exposure Management, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Define fields and weights for the risk rule for Unified Security Exposure Management risk calculators

Customize risk rule parameters and weights to generate risk scores that reflect your organization's specific finding and asset data. By selecting relevant fields for the risk rule, you can create an effective risk scoring framework that meets your organization's unique needs.

## Before you begin

Additionally, you can use attributes in the configuration\_item \[cmdb\_ci\] in the Configuration Management Database \(CMDB\) to help you create logic for your Unified Security Exposure Management risk calculators. If, for example, you determine that CIs that are external-facing in your organization are more vulnerable and might require immediate remediation, you can assign attributes such as **Internet Facing** for these CIs. This attribute, and others, are listed in the Common Service Data Model release notes for the Orlando family release. For current information and guidance on the CMDB, see the following topics:

-   [Common Service Data Model conceptual model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/csdm-conceptual-model.md)
-   [CMDB schema model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/c_ConfigurationManagementDatabase.md)

Role required: sn\_sec\_cmn.admin \(read-only viewers: sn\_sec\_cmn.read\)

## Procedure

1.  Navigate to **All** &gt; **Vulnerability Response** &gt; **Administration** &gt; **Vulnerability Calculators**.

2.  On the Vulnerability Calculators page, select **Default Risk Calculator**.

3.  Navigate to **Vulnerability Calculator page** &gt; **Vulnerability Calculator Rules tab** &gt; **Default Risk Rule**.

4.  In the Risk Calculator Criteria section of the Vulnerability Risk Rule page, set the weight for each criterion according to its importance in the overall risk score calculation.

5.  To deactivate the rule, you must clear the **Active** check box.

6.  To add risk rule fields to the Risk Calculator Criteria, select **Add criteria**.

7.  On the form, fill in the fields.

<table id="table_iby_f32_ppb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Choose reference table

</td><td>

Table that you use to define the risk score weightage. You can select one of these options:-   **Vulnerable Item**: Add fields that are directly dot-walkable from the vulnerable item \(VI\).​
-   **Vulnerable Item - Configuration Item**: Add dot-walkable fields that are part of the base table extensions, such as the Hardware table. These fields aren’t part of the base table \(cmdb\_ci\).
-   **Vulnerable Item - Vulnerability**: Add dot-walkable fields that are part of the tables that extend the base table, for example, third party Entry. These fields aren’t part of the Vulnerability Entry base table.
-   **Vulnerable Item Reference Table**: Add fields that are a part of the Related tables \(m2m\) or tables that have a reference to the vulnerable item. These fields aren’t directly dot-walkable from the VI.
-   **Configuration Item Reference Table**: Add fields that are a part of the Related tables \(m2m\) of cmdb\_ci or tables that have a reference to cmdb\_ci. These fields aren’t directly dot-walkable from the VI.
-   **Vulnerability Reference Table**: Add fields that are a part of the Related tables \(m2m\) of sn\_vul\_entry or tables that have a reference to sn\_vul\_entry. These fields aren’t directly dot-walkable from the VI.
-   **Custom Conditions**: Use this option to assign weights to the rule by evaluating the condition. For example, the internet-facing filter determines if a configuration item \(CI\) is external or internal.


</td></tr><tr><td>

Table

</td><td>

Field that appears only when one of the following options is selected from the Choose reference table:-   **Vulnerable Item -&gt; Configuration Item**
-   **Vulnerable Item -&gt; Vulnerability**
-   **Vulnerable Item Reference Table**
-   **Configuration Item Reference Table**
-   **Vulnerability Reference Table**


</td></tr><tr><td>

Field

</td><td>

Field to be used for risk score calculation for this rule.

</td></tr><tr><td>

Aggregation

</td><td>

Field that appears only when a reference table is selected from the Choose reference table. Select the minimum or maximum value to be considered for calculations when Field is selected from the Related tables \(m2m\).

</td></tr><tr><td>

Weight

</td><td>

Weightage of this field within the risk rule. The value must be an integer from 0 through 100.

</td></tr><tr><td>

Define Value Weightage

</td><td>

Component to assign weights to each field value. For numeric fields, field values can be defined as a range \(for example, 1–5\). The weights must be integer between 0–100.**Note:** This field doesn’t appear if the Custom Conditions option is selected from the Choose reference table.

</td></tr><tr><td>

Condition table

</td><td>

Field that appears only when Custom conditions are selected from the Choose reference table. Select a condition from the list.

</td></tr><tr><td>

Field name

</td><td>

Field that appears only when Custom conditions are selected from the Choose reference table. Enter a name for the risk criteria.

</td></tr><tr><td>

Condition

</td><td>

Field that appears only when Custom conditions are selected from the Choose reference table. Preview the items in this table that match the defined conditions.**Note:** After you integrate with Early Warning for Security Exposure Management, the early warning flag and Admiralty score become available as risk rule criteria, giving you finer control over how early warnings affect your vulnerability scores. For more information, see [Early Warning for Security Exposure Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/armis-early-warning-integration.md).

</td></tr></tbody>
</table>8.  Select **Submit**.

9.  In the Rule page, activate and reapply the rule to reevaluate the risk score on the active vulnerable items.

    **Note:** Starting with version 23.0 of Vulnerability Response, in case of:

    -   **Default Risk Calculator** rule: Whenever the risk score on a vulnerable item \(VIT\) changes, the following details are documented in the Notes section of the VIT:
        -   Calculator group name
        -   Calculator name
        -   Field values that have a weightage greater than 1 and their risk score contribution.
        -   Final risk score
    -   **Vulnerability Severity** risk rule: Whenever the risk score is updated on a VIT, the **Notes** section is updated with the following details:
        -   Calculator group name
        -   Calculator name: Depending on whether the calculator rule is based on a template or a script, the name is appended with the details in brackets. To modify or view the basis of the calculator rule, select any rule and select the **Advanced view** check box. From the **Value type** drop-down box, select the required option. If **Template** is selected, the risk score is updated according to the specified condition in the rule. If **Script** is selected, you can either add or update the existing script.

## Example

Example 1: Add a source severity as a criterion for a risk rule.

Use case: Third-party vendors, like Qualys and Tenable, provide their own scores. These scores are populated in the **Source Severity** field on the sn\_vul\_entry table. Use this field for risk score calculations. To use this score to compute the risk score, do the following:

1.  Navigate to the Risk rule page.
2.  To deactivate the rule, clear the **Active** check box.
3.  To add risk rule fields to the Risk Calculator Criteria, select **Add criteria**.
4.  From the Choose reference table list, select **Vulnerable item**.
5.  From the Field list, select **Vulnerability.Source Severity**.
6.  In the **Weight** field, enter the relative importance of this field within the risk rule. The value must be an integer from 0 through 100.
7.  In the Define Value Weightage section, add field values, and assign a weight to them.

    \[Omitted image "risk-rule-vi-example.jpg"\] Alt text: Risk rule VI example.

8.  Select **Submit**.

Example 2: Add a business criticality as a criterion for a risk rule.

Use case: Let's assume your organization has many business services. The configuration item \(CI\) LINUX-SF-6381 is being used by the following services:

|Business service|Criticality|
|----------------|-----------|
|Cloud Management|1 - Most critical|
|E-Commerce|2 - Somewhat critical|
|Client services|3 - Less critical|
|Travel and Expense|4 - Not critical|

The mapping between the CI and services is stored in the Related Services \[sn\_vul\_m2m\_ci\_services\] table. When a vulnerability is found in the asset LINUX-SF-6381, a vulnerable item \(VI\) is created. You can use the value of the business criticality from the affected services to compute the risk score for this VI. To use the criticality value of these services to compute the risk score, do the following:

1.  Navigate to the Risk rule page.
2.  To deactivate the rule, clear the **Active** check box.
3.  To add risk rule fields to the Risk Calculator Criteria, select **Add criteria**.
4.  From the Choose reference table list, select **Configuration Item Reference Table**.
5.  From the Table list, select **Related Services \[sn\_vul\_m2m\_ci\_services\]**.
6.  From the Field list, select **Service.Business criticality**.
7.  In the **Aggregation** field, select **Minimum** to retrieve the most critical service for this use case \(**1- Most critical** value\) or Maximum to retrieve the least critical service for this use case \(**4 – Not critical** value\) for this use case.
8.  In the **Weight** field, enter the relative importance of this field within the risk rule. The value must be an integer from 0 through 100.
9.  In the Define Value Weightages section, add field values, and assign a weight to them.

    \[Omitted image "risk-rule-ci-ref-table-define-value-weightages.png"\] Alt text: Risk rule CI reference table.

10. Select **Submit**.

Example 3: Add a conditional criterion to the risk calculator.

Let's assume that an organization has multiple configuration items \(CIs\), of which only a few can be accessed by an external user. You can add risk score weightages for these outward-facing CIs.

**Note:** You can identify these CIs by their name. The names start with 'external'.

To add a conditional criterion to the risk rule, do the following:

1.  Navigate to the Risk rule page.
2.  To deactivate the rule, clear the **Active** check box.
3.  To add risk rule fields to the Risk Calculator Criteria, select **Add criteria**.
4.  From the Choose reference table list, select **Custom conditions**.
5.  From the Condition table list, select **Configuration item**.
6.  In the **Field name** field, enter the name **CI Exposure**.
7.  In the **Weight** field, enter the relative importance of this field within the risk rule. The value must be an integer from 0 through 100.
8.  In the **Condition** field, select **Name** &gt; **starts with** and enter the value **external**.

    \[Omitted image "risk-rule-custom-conditions.jpg"\] Alt text: Custom conditions for a new risk rule.

9.  Select **Submit**.

    **Note:** Adding conditional criteria to your risk rule might degrade performance.


**Related topics**  


[Vulnerability Response calculators and vulnerability calculator rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/vulnerability-response/vuln-calculators-rules.md)

[Create a Vulnerability Response calculator](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/vulnerability-response/create-vul-calculator.md)

[Filtering within Vulnerability Response](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/vulnerability-response/vr-filtering.md)

