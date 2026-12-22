---
title: Configure line items for a benefit summary in Social Benefits Playbook
description: Configure the line items displayed in the benefits summary.Build the logic that adds a Household Size line item to the Benefit Summary card when the number of applicants is two or more.Build the logic that adds an expenses line item to the Benefit Summary card only when monthly expenses exceed a designated value.Build the logic that adds a Receiving Disability Payments line item to the Benefit Summary card when a constituent indicates that they receive disability payments.Create a Total Benefit Amount line item that shows the total benefits on the Benefit Summary card.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-config-sbp-benefit-summary-line-items.html
release: brazil
topic_type: concept
last_updated: "2026-03-29"
reading_time_minutes: 6
breadcrumb: [Build benefit summary, Configure benefit summary, Social Benefits Playbook, Playbooks and Solutions, Configure agent workspaces, Configure, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
solution_area: CRM and Industry
solution_area_id: SOLU001
solution_area: CRM and Industry
solution_area_id: SOLU001
solution_area: CRM and Industry
solution_area_id: SOLU001
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure line items for a benefit summary in Social Benefits Playbook

Configure the line items displayed in the benefits summary.

Social Benefits Playbook provides several default line items that you can add to the benefit summary displayed to applicants. Use one or more as needed.

After configuring all benefit summary line items, update the Social Benefit Case with the benefit summary information and activate the flow. For more information, see [Update the Social Benefit Case record and activate the flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-sbp-benefit-summary-case-record.md).

## Create the household size line item

Build the logic that adds a Household Size line item to the Benefit Summary card when the number of applicants is two or more.

### Before you begin

Role required: admin

### Procedure

1.  Select **+** to add an action on the following line.

2.  Select **Action**.

3.  In **Search Actions**, enter `look up`, then select **Look Up Records**.

4.  Enter the following information:

<table><thead><tr><th>

Field

</th><th>

Value

</th></tr></thead><tbody><tr><td>

Action

</td><td>

Look Up Records

</td></tr><tr><td>

Table

</td><td>

Applicant \(sn\_svc\_appl\_info\_applicant\)

</td></tr><tr><td>

Conditions

</td><td>

Case \| is \| Trigger - Record Updated &gt; Social Benefit Case Record**Note:** Use the Data pill picker to enter the condition.

</td></tr><tr><td>

Order by

</td><td>

a to z

</td></tr><tr><td>

Max Results

</td><td>

1000

</td></tr></tbody>
</table>5.  Select **Done**.

6.  Select **+**, then select **Flow Logic**.

7.  Select **If** and enter the following information:

    |Field|Value|
    |-----|-----|
    |Condition Label|Number of applicants is greater or equal to 2|
    |Condition 1|Look Up Records &gt; Count \| greater than or is \| 2|

8.  Select **Done**.

9.  Select **Action**.

10. Search for `Summary card item`.

11. Select **Add summary card item** and enter the following information:

    |Field|Value|
    |-----|-----|
    |Action|Add summary card item|
    |Summary Card Item Label|Household size|
    |Summary Card JSON|Flow Variables &gt; benefitSummaryJson|

    For **Summary Card Item Value**, enter the following script:

    ```
    /*
    **Access Flow/Action data using the fd_data object. Script must return a value.
    **Order number is offset by +1 in Error Handling Section.
    **Available options display upon pressing "." after fd_data
    **example: var shortDesc = fd_data.trigger.current.short_description;
    **return shortDesc;
    */
    
    var tempTotal = 75;
    if(fd_data._6__look_up_records.count > 2)
        tempTotal = tempTotal * (fd_data._6__look_up_records.count - 1);
    
    var finalTotal = tempTotal.toString();
    
    return '$'+finalTotal+' /mo';
    ```

12. Select **Done**.

13. Under **Add summary card item**, select **+**.

14. Select **Flow Logic**, then select **Set Flow Variables**.

15. Select **+**.

16. Enter the following information:

    |Field|Value|
    |-----|-----|
    |Name|benefitSummaryJson|
    |Data|Add Summary Card item &gt; Summary Card Output JSON|

17. Select **+** to add another row.

18. Enter the following information:

<table id="id_myy_f13_4lc"><thead><tr><th>

Field

</th><th>

Value

</th></tr></thead><tbody><tr><td>

Name

</td><td>

benefitSummaryTotal

</td></tr><tr><td>

Data

</td><td>

```
/*
**Access Flow/Action data using the fd_data object. Script must return a value.
**Order number is offset by +1 in Error Handling Section.
**Available options display upon pressing "." after fd_data
**example: var shortDesc = fd_data.trigger.current.short_description;
**return shortDesc;
*/

if(fd_data._6__look_up_records.count == 2)
    return fd_data.flow_var.benefitsummarytotal + 75;
else{
    var tempTotal = (fd_data._6__look_up_records.count - 1) * 75;
    return fd_data.flow_var.benefitsummarytotal + tempTotal;
}
```

</td></tr></tbody>
</table>19. Select **Done**.


### Result

The household size line Item is added to the main benefits summary.

## Configure the expenses line item

Build the logic that adds an expenses line item to the Benefit Summary card only when monthly expenses exceed a designated value.

### Before you begin

Role required: admin

### Procedure

1.  Select **+** right before **Add summary card total**.

2.  Select **Action**, then search for and select **Look Up Records**.

3.  Enter the following information:

    |Field|Value|
    |-----|-----|
    |Action|Look Up Records|
    |Table|Expense Detail \[sn\_svc\_appl\_info\_expense\_details\]|
    |Conditions|Case \| is \| Trigger - Record Updated &gt; Social Benefit Case Record|
    |Order by|a to z|
    |Max Results|1,000|

4.  Select **Done**.

5.  Select the plus icon **+**, then select **Flow Logic**.

6.  Select **For Each**.

7.  Select **Look Up Records** &gt; **Expense Detail Records**.

8.  Select **Done**.

9.  Select **Flow Logic**, then select **Set Flow Variables**.

10. Select the plus icon **+**, and enter the following information:

<table><thead><tr><th>

Field

</th><th>

Value

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Look Up Records

</td></tr><tr><td>

Data

</td><td>

```
/*
**Access Flow/Action data using the fd_data object. Script must return a value.
**Order number is offset by +1 in Error Handling Section.
**Available options display upon pressing "." after fd_data
**example: var shortDesc = fd_data.trigger.current.short_description;
**return shortDesc;
*/

var tempPaymentFrequency = fd_data._11__for_each.item.payment_frequency;
var totalExpenses = parseFloat(fd_data._11__for_each.item.amount);
var currentTotal = parseFloat('0');

if(!gs.nil(fd_data.flow_var.expensetotal))
    currentTotal = parseFloat(fd_data.flow_var.expensetotal);

if (tempPaymentFrequency == "every_2_weeks")
    totalExpenses = totalExpenses * 2;
else if (tempPaymentFrequency == "weekly")
    totalExpenses = totalExpenses * 4;
else if (tempPaymentFrequency == "once_a_year")
    totalExpenses = totalExpenses / 12;
else
    totalExpenses = totalExpenses;

totalExpenses = parseFloat(totalExpenses);

return (parseFloat(currentTotal) + parseFloat(totalExpenses)).toFixed(2);
```

</td></tr></tbody>
</table>11. Select **Done**.

12. Select **+**.

13. Select **Flow Logic**, then select **If**.

14. Enter the following information:

    |Field|Value|
    |-----|-----|
    |Condition Label|Expenses are more than `[Value]` a month|
    |Condition 1|Flow Variables &gt; expenseTotal \| Greater than or is \| `[Value]`|

15. Select **Done**.

16. Select **Action**, then search for and select **Add Summary Card Item**.

17. Enter the following information:

    |Field|Value|
    |-----|-----|
    |Summary Card Item Label|Expenses are more than `[Value]` a month|
    |Summary Card Item Value|$100/mo|
    |Summary Card JSON|Flow Variables &gt; benefitSummaryJson|

18. Select **Done**.

19. Select **+**, then select **Flow Logic**, then select **Set Flow Variables**.

20. Select **+**.

21. Enter the following information:

    |Field|Value|
    |-----|-----|
    |Name|BenefitSummaryJson|
    |Data|Add Summary Card Item &gt; SummaryCard OutputJSON|

22. Select the plus icon **+** to add another row.

23. Enter the following information:

<table><thead><tr><th>

Field

</th><th>

Value

</th></tr></thead><tbody><tr><td>

Name

</td><td>

benefitSummaryTotal

</td></tr><tr><td>

Data

</td><td>

```
/*
**Access Flow/Action data using the fd_data object. Script must return a value.
**Order number is offset by +1 in Error Handling Section.
**Available options display upon pressing "." after fd_data
**example: var shortDesc = fd_data.trigger.current.short_description;
**return shortDesc;
*/

return fd_data.flow_var.benefitsummarytotal + 100;
```

</td></tr></tbody>
</table>24. Select **Done**.


### Result

The expenses line Item is added to the main benefits summary.

## Create the receiving disability payments line item

Build the logic that adds a Receiving Disability Payments line item to the Benefit Summary card when a constituent indicates that they receive disability payments.

### Before you begin

Role required: admin

### Procedure

1.  Select **+**.

2.  Select **Flow Logic**, then select **If**.

3.  Enter the following information:

    |Field|Value|
    |-----|-----|
    |Condition Label|Receiving Disability Payments|
    |Condition 1|Trigger - Record Updated &gt; Social Benefit Case Record &gt; Are you currently receiving disability payments \| is \| Yes|

4.  Select **Done**.

5.  Select **Action**, then search for and select **Add Summary Card Item**.

6.  Enter the following information:

    |Field|Value|
    |-----|-----|
    |Summary Card Item Label|Receiving disability payments|
    |Summary Card Item Value|-$50/mo|
    |Summary Card JSON|Flow Variables &gt; benefitSummaryJson|

7.  Select **Done**.

8.  Select **+**.

9.  Select **Flow Logic**, then select **Set Flow Variables**.

10. Select **+**.

11. Enter the following information:

    |Field|Value|
    |-----|-----|
    |Name|BenefitSummaryJson|
    |Data|Add Summary Card Item &gt; Summary Card Output JSON|

12. Select **+** to add another row.

13. Enter the following information:

<table><thead><tr><th>

Field

</th><th>

Value

</th></tr></thead><tbody><tr><td>

Name

</td><td>

BenefitSummaryTotal

</td></tr><tr><td>

Data

</td><td>

```
/*
**Access Flow/Action data using the fd_data object. Script must return a value.
**Order number is offset by +1 in Error Handling Section.
**Available options display upon pressing "." after fd_data
**example: var shortDesc = fd_data.trigger.current.short_description;
**return shortDesc;
*/

return fd_data.flow_var.benefitsummarytotal - 50;
```

</td></tr></tbody>
</table>14. Select **Done**.


### Result

The 'Receiving disability payments' line Item is added to the main benefits summary.

## Configure the total benefit amount line item

Create a Total Benefit Amount line item that shows the total benefits on the Benefit Summary card.

### Before you begin

Role required: admin

### Procedure

1.  Select **Add Summary Card Total**.

2.  Enter the following information:

<table id="simpletable_mhr_vd3_4lc"><thead><tr><th>

Field

</th><th>

Value

</th></tr></thead><tbody><tr><td>

Action

</td><td>

Add summary card total

</td></tr><tr><td>

Summary Card JSON

</td><td>

Flow Variables &gt; BenefitSummaryjson

</td></tr><tr><td>

Summary Card Total Label

</td><td>

Total benefit amount

</td></tr><tr><td>

Summary Card Total

</td><td>

```
/*
**Access Flow/Action data using the fd_data object. Script must return a value.
**Order number is offset by +1 in Error Handling Section.
**Available options display upon pressing "." after fd_data
**example: var shortDesc = fd_data.trigger.current.short_description;
**return shortDesc;
*/

var tempTotal = fd_data.flow_var.benefitsummarytotal;
var finalTotal = tempTotal.toString();
return "$"+finalTotal+' /mo';
```

</td></tr></tbody>
</table>3.  Select **Done**.

4.  Select **Set Flow Variables** and verify the following values:

    |Field|Value|
    |-----|-----|
    |Name|benefitSummaryJson|
    |Summary Card JSON|Add summary card total &gt; summaryCardOutputjson|

5.  Select **Done**.


### Result

The total benefits line Item is added to the main benefits summary.

### What to do next

Update the Social Benefit Case with the benefit summary information and activate the flow. For more information, see [Update the Social Benefit Case record and activate the flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-sbp-benefit-summary-case-record.md).

