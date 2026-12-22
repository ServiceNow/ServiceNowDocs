---
title: Configure the eligibility pre-screener in Social Benefits Playbook
description: Configure the intake-stage preliminary verification checklist to determine whether an applicant is eligible to begin an application for one or more social benefits. Use the Social Benefits Preliminary Verification decision table to define the inputs and conditions that determine which benefits the applicant may qualify for.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-configure-preliminary-verification-ui-sbp.html
release: brazil
topic_type: task
last_updated: "2025-07-31"
reading_time_minutes: 1
breadcrumb: [Configure Eligibility Rules Engine, Social Benefits Playbook, Playbooks and Solutions, Configure agent workspaces, Configure, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure the eligibility pre-screener in Social Benefits Playbook

Configure the intake-stage preliminary verification checklist to determine whether an applicant is eligible to begin an application for one or more social benefits. Use the Social Benefits Preliminary Verification decision table to define the inputs and conditions that determine which benefits the applicant may qualify for.

## About this task

Create a pre-screener that gives constituents an early indication of eligibility before they start an application. Conditions evaluate responses to pre-eligibility questions to determine whether the applicant qualifies to apply. You can set multiple conditions for a single benefit.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Decision Tables**.

2.  Select the **Social Benefits Preliminary Verification** decision table by selecting the label.

3.  Select **Create Draft**.

4.  Under Inputs, enter one or more labels for your desired verification questions, and select **String** as Type.

    **Note:** Default inputs are prepopulated. Admins can add and remove inputs as needed, and add the necessary condition columns for each input using the condition builder. These conditions determine the outcome of the policy.

5.  Select **Add condition column** for the `applied_for_benefits_past_year` input.

6.  In the dialog box, verify that **Default operator** is set to **is**.

7.  Select **Done**.

8.  Repeat the previous three steps, selecting **Add condition column** next to each input, until every input has a condition column.

9.  Use the dropdown to set what combination of answers will yield an approval or denial.

10. In the Conditions table, hover over the second line from the left until a **+** sign appears, and select the **+** sign to add a new row.

11. Set the conditions in each row.

    The following are example entries that can be used for the default inputs.

    |Column|Row 1|Row 2|
    |------|-----|-----|
    |applied\_for\_benefits\_past\_year|is No|is No|
    |currently\_employed|is Yes|is Yes|
    |disability\_payments|is Yes|is No|
    |Eligible Benefit|Nutrition Assistance|Temporary Financial Assistance|

    For each cell, select the cell and then specify the operator and value. For the **Eligible Benefit** cells, search for and select the benefit in the dropdown list.

12. Select **Save**.

13. Select **Publish**.

14. In the dialog box, select **Publish**.

15. Select **Save**.

    more steps

16. At the modal pop-up, select **Publish**.


## Result

The decision table is published and the pre-screener uses the conditions you set.

