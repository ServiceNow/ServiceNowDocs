---
title: Create a PaCE Eligibility Policy from a template
description: Use an existing policy template to quick-start a new eligibility policy that shares a similar set of data sources.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-config-sbp-pace-policy-from-template.html
release: brazil
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 2
breadcrumb: [Create a PaCE eligibility policy, Configure Eligibility Rules Engine Policies, Configure Eligibility Rules Engine, Social Benefits Playbook, Playbooks and Solutions, Configure agent workspaces, Configure, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a PaCE Eligibility Policy from a template

Use an existing policy template to quick-start a new eligibility policy that shares a similar set of data sources.

## Before you begin

Role required: admin

## Procedure

1.  From the CRM Workspace sidebar, navigate to the **Policy Home** &gt; **Templates** &gt; **All Templates** and select the desired template.

2.  Right-click and select **Reload**.

3.  Select **Activate**.

4.  In the **Activate Template** dialog box, select **Activate**.

5.  Select **Policy Home**, then select **All Policies**.

6.  Select **New**, and select the newly-created template.

7.  On the form, fill in the fields with the details of the policy you are creating.

    The following are example values for a criterion that validates state of primary residence against a list of eligible states:

    |Field|Value|
    |-----|-----|
    |Policy Name|Residency Check|
    |Description|Applicant is a resident within the State|

8.  Select the **Policy Builder** tab.

9.  On the **If** form, fill in the fields.

    The following are example values for the **If** condition for a criterion that checks state of primary residence:

    |Field|Value|
    |-----|-----|
    |Condition description|Applicant is a state resident|
    |Source|Record references &gt; Primary Applicant &gt; State / Province|
    |Operator|contains|
    |Value|CA|

10. On the **Or** form, fill in the fields.

    The following are example values for the **Or** condition for a criterion that checks state of primary residence:

    |Field|Value|
    |-----|-----|
    |Source|Record references &gt; Primary Applicant &gt; State / Province|
    |Operator|contains|
    |Value|California|

11. On the **Then** form, fill in the fields.

    The following are example values for the **Then** condition for a criterion that checks state of primary residence:

    |Field|Value|
    |-----|-----|
    |Decision|Compliant|
    |Output type|Result|
    |Data|Applicant is a resident of CA|

12. Select **Add else**, and fill in the fields.

    The following are example values for the **Add else** condition for a criterion that checks state of primary residence:

    |Field|Value|
    |-----|-----|
    |Decision|Non-compliant|
    |Output type|Result|
    |Data|Applicant is NOT resident of CA, indicated state in application is: API variables &gt; Case Reference &gt; State|

    **Note:** Use the data pill picker to add API variables &gt; Case Reference &gt; State.

13. Select **Save**, then select **Publish**.

14. On the pop-up modal, select the check box for **Activate this Policy**, then select **Publish without testing** to confirm activation of the policy.


## Result

The policy is now activated and can be used to evaluate eligibility for any open Social Benefits case. A version of the policy should appear in the Version Management tab, as will any subsequent updates to the policy. You can publish any version of the policy at any time. For more information on PaCE policy version control, see [Manage PaCE policy versions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/pace-policy-versions.md).

