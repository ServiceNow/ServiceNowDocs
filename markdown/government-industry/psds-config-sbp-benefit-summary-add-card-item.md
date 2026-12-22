---
title: Add the base rate summary card item
description: Create the benefit summary base rate, which is the first line item on the Benefit Summary card.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-config-sbp-benefit-summary-add-card-item.html
release: brazil
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 1
breadcrumb: [Build benefit summary, Configure benefit summary, Social Benefits Playbook, Playbooks and Solutions, Configure agent workspaces, Configure, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add the base rate summary card item

Create the benefit summary base rate, which is the first line item on the Benefit Summary card.

## Before you begin

Role required: admin

## About this task

## Procedure

1.  Select **Add summary card item**.

    **Note:** Add if/else conditions to the flow to conditionally add or deduct fees on the summary card. Conditions can evaluate any application attribute, such as household size or applicant gross income, before a summary card item is created.

2.  On the form, fill in the fields to update the card item.

    |Field|Value|
    |-----|-----|
    |Action|Add summary card item|
    |Summary Card Item Label|`[Benefit Program]` Base Rate|

3.  Select **Toggle scripting on** for **Summary Card Item Value**, and enter the following script in the field:

    ```
    /*
    **Access Flow/Action data using the fd_data object. Script must return a value.
    **Order number is offset by +1 in Error Handling Section.
    **Available options display upon pressing "." after fd_data
    **example: var shortDesc = fd_data.trigger.current.short_description;
    **return shortDesc;
    */
    
    var tempBaseRate = fd_data.trigger.current.product.cost;
    var finalBaseRate = tempBaseRate.toString();
    
    return '$' + finalBaseRate + ' /mo';
    ```

4.  In the **Summary Card JSON** field, select **Flow Variables &gt; benefitSummaryJson**.

5.  Select **Done**.


