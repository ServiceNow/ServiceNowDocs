---
title: Create a PaCE Eligibility Policy using a data collector
description: Use data collectors to build complex PaCE policies, such as those involving financial calculations. A data collector is a variable that collects data from ServiceNow or an external data source to use in the policy logic.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-config-sbp-pace-policy-from-dc.html
release: brazil
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 2
breadcrumb: [Create a PaCE eligibility policy, Configure Eligibility Rules Engine Policies, Configure Eligibility Rules Engine, Social Benefits Playbook, Playbooks and Solutions, Configure agent workspaces, Configure, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a PaCE Eligibility Policy using a data collector

Use data collectors to build complex PaCE policies, such as those involving financial calculations. A data collector is a variable that collects data from ServiceNow or an external data source to use in the policy logic.

## Before you begin

Role required: admin

## Procedure

1.  From the CRM Workspace sidebar, navigate to **Policy Home** &gt; **All Policies** &gt; **New**.

2.  Select **New blank policy**.

3.  On the form, fill in the fields with the details of the policy you are creating.

    The following are example values for a criterion that validates total monthly household income against a threshold:

    |Field|Value|
    |-----|-----|
    |Policy Name|Monthly Gross Income|
    |Description|Total monthly household income before pre-tax contributions and taxes from all jobs or self-employment.|

4.  Select **Policy Builder**, select **Data collectors**, then select **Add**.

5.  Select the **Household - Monthly Gross Income** data collector, then select **Next**.

    This data collector is included by default. You can modify it, or create another data collector to use in this step.

6.  On the **Details** tab, fill in the **Label** field with a brief description of the selected data collector.

7.  Select **Inputs**, and use the data pill picker to set **Case Sys ID** to **API Variables &gt; Case Reference &gt; Sys ID**.

8.  Select **Save**.

    Confirm that the chosen data collector appears in the Data collectors tab.

9.  Select **Config Parameters**, then select **Add**.

10. Select **New**.

11. On the Add config parameter form, fill in the fields, then select **Save**.

    The following are example parameters for a criterion that validates total monthly household income against a threshold of $2,500:

    |Field|Value|
    |-----|-----|
    |Label|Income Limit|
    |Type|Integer|
    |Default value|2,500|

    **Note:** A popup confirms the Income Limit config parameter was inserted.

12. On the **If** form, fill in the fields.

    The following are example values for the **If** condition for a criterion that validates total monthly household income against a threshold of $2,500:

    |Field|Value|
    |-----|-----|
    |Condition description|Total Gross income= &lt;=2,500|
    |Source|Data collectors &gt; Household - Monthly Gross Income &gt; Total Gross Income|
    |Operator|less than or is|
    |Value|Config parameters &gt; Income Limit|

13. On the **Then** form, fill in the fields.

    The following are example values for the **Then** condition for a criterion that validates total monthly household income against a threshold of $2,500:

    |Field|Value|
    |-----|-----|
    |Decision|Compliant|
    |Output type|Result|
    |Data|The total monthly gross income of all applicants is less than or is Config parameters &gt; Income Limit.|

    **Note:** Use the data pill picker to add Config parameters &gt; Income Limit.

14. Select **Add else**, and fill in the fields.

    The following are example values for the **Else** condition for a criterion that validates total monthly household income against a threshold of $2,500:

    |Field|Value|
    |-----|-----|
    |Decision|Non-compliant|
    |Output type|Result|
    |Data|The total monthly gross income of all applicants is more than Config parameters &gt; Income Limit.|

    **Note:** Use the data pill picker to add Config parameters &gt; Income Limit.

15. Select **Save**, then select **Publish**.

16. On the pop-up modal, select the check box for **Activate this Policy**, then select **Publish without testing** to confirm activation of the policy.


## Result

The policy is now activated and can be used to evaluate eligibility for any open Social Benefits case. A version of the policy should appear in the Version Management tab, as will any subsequent updates to the policy. You can publish any version of the policy at any time. For more information on PaCE policy version control, see [Manage PaCE policy versions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/pace-policy-versions.md).

