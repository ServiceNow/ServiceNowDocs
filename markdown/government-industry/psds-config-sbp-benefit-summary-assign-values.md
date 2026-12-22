---
title: Review flow variables and assign values
description: Update the values of the OOTB flow variables so that the benefit summary total includes the base benefit amount.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-config-sbp-benefit-summary-assign-values.html
release: brazil
topic_type: task
last_updated: "2026-03-28"
reading_time_minutes: 1
breadcrumb: [Build benefit summary, Configure benefit summary, Social Benefits Playbook, Playbooks and Solutions, Configure agent workspaces, Configure, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Review flow variables and assign values

Update the values of the OOTB flow variables so that the benefit summary total includes the base benefit amount.

## Before you begin

Role required: admin

## Procedure

1.  Select **Set Flow Variables** and verify that the name is set to **benefitSummaryTotal**.

2.  Under **Data**, select the script icon and enter the following script:

    ```
    /*
    **Access Flow/Action data using the fd_data object. Script must return a value.
    **Order number is offset by +1 in Error Handling Section.
    **Available options display upon pressing "." after fd_data
    **example: var shortDesc = fd_data.trigger.current.short_description;
    **return shortDesc;
    */
    
    return fd_data.flow_var.benefitsummarytotal + fd_data.trigger.current.product.cost;
    ```

3.  Select **Done**.

4.  Select **Set Flow Variables** on the following line, and verify the following values are displayed:

    |Field|Value|
    |-----|-----|
    |Name|benefitSummaryjson|
    |Data|Add Summary Card Item &gt; Summary Card Output JSON|

5.  Select **Cancel**.


## Result

The flow should contain the trigger `Social Benefit Case Updated where (Stage is Process, and State is Assessment In Progress, and Pace execution changes, and Product is [Benefit Program]`, the Add summary card header action, a Set Flow Variables action, the Add summary card item action, and two Set Flow Variables actions.

