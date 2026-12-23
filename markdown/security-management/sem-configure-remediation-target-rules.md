---
title: Configuring remediation target rules
description: By configuring remediation target rules, you can set the expected time frame for addressing findings, similar to how service level agreements \(SLAs\) set deadlines for fixing vulnerabilities.Create remediation target rules to ensure the timely remediation of high-risk vulnerabilities by setting up a remediation target rule at the findings level.The remediation target \(RT\) date defines when a finding must be remediated. When a configured field on a finding changes, such as Risk rating, Priority rating, or Assignment group, the system can recalculate the RT date so that it stays accurate. Configure recalculation in a remediation target rule to help maintain accurate SLAs and avoid outdated or overdue target dates.The following examples show how the system recalculates the remediation target date for each recalculation option, for each field, and when more than one configured field changes.Evaluate the assignments, remediation target date, remediation tasks, exceptions, and risk score for a set of records \(VITs, AVITs, CVITs or TRs\) in the Security Exposure Management Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/security-management/sem-configure-remediation-target-rules.html
release: zurich
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 19
keywords: [Remediation target, Recalculate remediation target date, Re-evaluate assignments, Re-evaluate risk score, Re-evaluate remediation tasks, Re-evaluate remediation target date]
breadcrumb: [Configure rules to manage findings, Implement, Unified Security Exposure Management, Security Operations]
---

# Configuring remediation target rules

By configuring remediation target rules, you can set the expected time frame for addressing findings, similar to how service level agreements \(SLAs\) set deadlines for fixing vulnerabilities.

The base system ships with three remediation target rules that are applicable only for application vulnerable items:

-   **Critical Risk Rating Rule**: A remediation target with a 1-Critical risk rating, a remediation target of 15 days, and a reminder of 7 days before the target date.
-   **Medium-High Risk Rating Rule**: A remediation target with either a 2-High or 3-Medium risk rating, a remediation target of 30 days, and a reminder of 7 days before the target date.
-   **Less Critical Risk Rating Rule**: A remediation target with a 4-Low risk rating, a remediation target of 45 days, and a reminder of 7 days before the target date.

These rules are inactive by default. If you choose to edit one, rather than create a new one, remember to check the Active box before saving. The remediation target and reminder are calculated from the date and time the finding was last opened.

## Recalculation of remediation target date

As an administrator you can configure how the system recalculates the remediation target date when a selected field on a finding changes. You can configure the following fields to trigger recalculation:

-   Risk rating
-   Priority rating
-   Assignment group

-   Under normal conditions, the system calculates the RT date as:

    **Existing RT date** = **Target from \(date\)** + **Target \(days\)**

-   When a configured trigger field changes, the system can calculate a new RT date using the following formula. The selected recalculation option determines whether this new date replaces the existing RT date.

    **Recalculated RT date** = **Field change time** + **Target \(days\)**

    **Field change time** is the timestamp when the trigger field last changed. Target \(days\) is based on the remediation target rule that matches the finding's updated values.


The following table describes how each recalculation option applies to the RT date for the supported trigger fields.

<table id="table_ogs_hbs_3hc"><thead><tr><th>

Trigger Field

</th><th>

Recalculation option

</th><th>

Description

</th></tr></thead><tbody><tr><td rowspan="3">

Risk rating

</td><td>

Apply new target date

</td><td>

Updates the Remediation Target date to: Field change time + Target \(days\) based on the rule that matches the finding’s updated values.

</td></tr><tr><td>

Apply new target date, or keep existing if earlier

</td><td>

Compares the existing RT date with Field change time + Target \(days\) and applies the earlier date.

</td></tr><tr><td>

Apply new target date only if the Risk rating value increased

</td><td>

If the risk increases: Compares the existing RT date with Field change time + Target \(days\) and applies the earlier date. If the risk decreases: Compares the existing RT date with Field change time + Target \(days\) and applies the later date.

</td></tr><tr><td rowspan="3">

Priority rating

</td><td>

Apply new target date

</td><td>

Updates the Remediation Target date to: Field change time + Target \(days\) based on the rule that matches the finding’s updated values.

</td></tr><tr><td>

Apply new target date, or keep existing if earlier

</td><td>

Compares the existing RT date with Field change time + Target \(days\) and applies the earlier date.

</td></tr><tr><td>

Apply new target date only if the Priority rating value increased

</td><td>

If the priority increases, which means that it becomes more urgent, for example from P3 to P2: Compares the existing RT date with Field change time + Target \(days\) and applies the earlier date.If the priority decreases: Compares the existing RT date with Field change time + Target \(days\) and applies the later date.

</td></tr><tr><td rowspan="2">

Assignment group

</td><td>

Apply new target date

</td><td>

Updates the Remediation Target date to: Field change time + Target \(days\) based on the rule that matches the finding’s updated values.

</td></tr><tr><td>

Apply new target date, or keep existing if earlier

</td><td>

Compares the existing RT date with Field change time + Target \(days\) and applies the earlier date.

</td></tr></tbody>
</table>You can add more than one trigger field to a remediation target rule and select a separate recalculation option for each field. When trigger fields change, the system applies only one recalculation option:

-   If the fields change at different times, the system uses the option of the field that changed most recently.
-   If the fields change at the same time, for example in a single update, the system uses the option of the field with the highest precedence. The order of precedence is **Risk rating** &gt; **Priority rating** &gt; **Assignment group**. In the rule form, this is the lowest order number, so **Risk rating** wins.

For examples, see [Examples of recalculating a remediation target date](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/security-management/vulnerability-response/sem-recalculate-rt-date-examples.md).

For configuration steps, see [Recalculate a remediation target date](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/security-management/vulnerability-response/sem-recalculate-rt-date.md).

**Parent Topic:**[Configure rules to manage findings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/security-management/sem-configure-rules-manage-findings.md)

**Related topics**  


[Defining your own service level agreements \(SLAs\) using remediation target rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/security-management/sem-defining-your-own-sla.md)

## Create or edit remediation target rules

Create remediation target rules to ensure the timely remediation of high-risk vulnerabilities by setting up a remediation target rule at the findings level.

### Before you begin

Role required: See [Access control lists \(ACLs\) for administration rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/security-management/sem-acls-for-admin-rules.md)

### Procedure

1.  Navigate to **Workspaces** &gt; **Security Exposure Management Workspace**.

2.  Select **Administration** in the navigation pane.

3.  Select **Review** on the **Remediation target rules** tile.

4.  On the Rules page, select **Remediation target** in the navigation pane.

5.  Select **New**.

6.  On the remediation target rule form, enter the required details.

    For a full description of each field, see [Remediation target rule fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/security-management/vulnerability-response/sem-rt-rules-fields.md).

7.  Select **Save**.

    This rule goes into effect during the next run of the scheduled job, **Evaluate remediation targets** or when using the **Reapply** button on the Remediation target rules list view. The same is true when an existing rule is updated.


**Related topics**  


[Create or edit remediation target rules]()

[Recalculate a remediation target date](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/security-management/vulnerability-response/sem-recalculate-rt-date.md)

[Examples of recalculating a remediation target date](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/security-management/vulnerability-response/sem-recalculate-rt-date-examples.md)

## Recalculate a remediation target date

The remediation target \(RT\) date defines when a finding must be remediated. When a configured field on a finding changes, such as **Risk rating**, **Priority rating**, or **Assignment group**, the system can recalculate the RT date so that it stays accurate. Configure recalculation in a remediation target rule to help maintain accurate SLAs and avoid outdated or overdue target dates.

### Before you begin

**Note:** Recalculation includes overdue findings by default. To include overdue findings in the recalculation, set both the **sn\_sec\_wf.evaluate\_targetmissed\_records** and **sn\_sec\_cmn.evaluate\_targetmissed\_records** system properties to `true`.

Role required: admin

### Procedure

1.  Navigate to **Security Exposure Management** &gt; **Administration** &gt; **Remediation Target Rules**.

2.  Open an existing rule to make updates.

    If you must create a new rule, select **New**.

    For instructions, see [Create or edit a Vulnerability Response remediation target rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/security-management/vulnerability-response/create-time-to-remediate-rule.md).

3.  Turn on the **Recalculate target date** toggle.

    The toggle is off by default on each rule. For information about how recalculation works, see [Defining your own service level agreements \(SLAs\) using remediation target rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/security-management/sem-defining-your-own-sla.md). For what happens when more than one field changes, see [Examples of recalculating a remediation target date](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/security-management/vulnerability-response/sem-recalculate-rt-date-examples.md). If more than one field changes at the same time, the system uses the option of the field with the lowest order number: **Risk rating**, then **Priority rating**, then **Assignment group**.

4.  From the **When this field changes** list, select the field that should trigger recalculation of the RT date.

    -   **Risk rating**
    -   **Priority rating** \(appears in the list only after you set up the priority calculator\)
    -   **Assignment group**
5.  In the **Recalculate option** list, select how the system should recalculate the RT date when the field changes.

<table id="choicetable_recalculate_options"><thead><tr><th align="left" id="d446379e697">

Option

</th><th align="left" id="d446379e700">

Description

</th></tr></thead><tbody><tr><td id="d446379e706">

**Apply new target date**

</td><td>

Recalculates the RT date each time from the date the field changes, using the Target \(days\) of the rule that matches the finding's updated values. If the field change time is before the rule's **Target from \(date\)**, the system doesn't recalculate from the change. It applies the normal rule-computed date.

</td></tr><tr><td id="d446379e721">

**Apply new target date, or keep existing if earlier**

</td><td>

Recalculates the RT date each time the field changes and keeps the earlier of the new and existing target dates.

</td></tr><tr><td id="d446379e730">

**Apply new target date only if the column value increased**

</td><td>

Available only for **Risk rating** and **Priority rating**. Recalculates the RT date each time the field changes. Keeps the earlier target date only when the value increases, otherwise keeps the later date.For **Priority rating**, an increase means that the priority becomes more urgent, for example from P3 to P2.

</td></tr></tbody>
</table>6.  To recalculate the RT date for another field, select **Add field**, and then repeat the previous two steps.

    You can add all three fields. Each field has its own recalculation option. To remove a field, select the remove icon next to it. At least one field must be configured for recalculation to occur.

7.  Select **Save**.


### What to do next

For more information on remediation target rules, see:

-   [Vulnerability Response remediation target rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/security-management/vulnerability-response/time-to-remediate-rules.md)
-   [Create or edit a Vulnerability Response remediation target rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/security-management/vulnerability-response/create-time-to-remediate-rule.md)
-   [Examples of recalculating a remediation target date](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/security-management/vulnerability-response/sem-recalculate-rt-date-examples.md)

### Examples of recalculating a remediation target date

The following examples show how the system recalculates the remediation target date for each recalculation option, for each field, and when more than one configured field changes.

#### How the RT dates are calculated

The examples use the following formulas:

**Existing RT date** = **Target from \(date\)** + **Target \(days\)**

**Recalculated RT date** = **Field change time** + **Target \(days\)**

**Target \(days\)** comes from the remediation target rule that matches the finding.

#### Assumptions for the examples

The examples use the following values:

-   The finding's **Target from \(date\)** is Mar 1.
-   The field changes on Mar 10, and the system recalculates the RT date using the rule that matches the finding's updated values.
-   The remediation target rules set **Target \(days\)** by risk rating:
    -   Low risk: 30 days
    -   Medium risk: 15 days
    -   High risk: 10 days
-   The remediation target rules set **Target \(days\)** by priority rating:
    -   P2: 14 days
    -   P3: 30 days
-   The existing RT date was calculated using the rule that matched the finding before the change.

#### Apply new target date

The system always replaces the RT date with the recalculated RT date.

|Field and change|Existing RT date|Recalculated RT date|RT date after recalculation|What happens|
|----------------|----------------|--------------------|---------------------------|------------|
|**Risk rating**: Medium \(15 days\) to High \(10 days\)|Mar 16|Mar 20|Mar 20|The system applies the recalculated RT date: Mar 10 + 10 days = Mar 20.|
|**Priority rating**: P3 \(30 days\) to P2 \(14 days\)|Mar 31|Mar 24|Mar 24|The system applies the recalculated RT date: Mar 10 + 14 days = Mar 24.|
|**Assignment group**: Group A to Group B \(15 days\)|Mar 16|Mar 25|Mar 25|The system applies the recalculated RT date: Mar 10 + 15 days = Mar 25, even though it is later than the existing date.|

#### Apply new target date, or keep existing if earlier

The system keeps whichever of the existing and recalculated RT dates is earlier.

|Field and change|Existing RT date|Recalculated RT date|RT date after recalculation|What happens|
|----------------|----------------|--------------------|---------------------------|------------|
|**Risk rating**: Medium \(15 days\) to Low \(30 days\)|Mar 16|Apr 9|Mar 16|The system compares Mar 16 with the recalculated RT date \(Mar 10 + 30 days = Apr 9\) and keeps the earlier date.|
|**Priority rating**: P3 \(30 days\) to P2 \(14 days\)|Mar 31|Mar 24|Mar 24|The system compares Mar 31 with the recalculated RT date \(Mar 10 + 14 days = Mar 24\) and applies the earlier date.|
|**Assignment group**: Group A to Group B \(15 days\)|Mar 16|Mar 25|Mar 16|The system compares Mar 16 with the recalculated RT date \(Mar 10 + 15 days = Mar 25\) and keeps the earlier date.|

#### Apply new target date only if the column value increased

This option is available for **Risk rating** and **Priority rating**. If the value increases, the system keeps the earlier date. Otherwise, it keeps the later date. For risk rating, an increase means that the rating becomes more severe. For priority rating, an increase means that the priority becomes more urgent.

**Note:** This option isn't available for **Assignment group**.

|Field and change|Existing RT date|Recalculated RT date|RT date after recalculation|What happens|
|----------------|----------------|--------------------|---------------------------|------------|
|**Risk rating** increases: Low \(30 days\) to High \(10 days\)|Mar 31|Mar 20|Mar 20|The value increased, so the system applies the earlier of Mar 31 and the recalculated RT date \(Mar 10 + 10 days = Mar 20\).|
|**Risk rating** decreases: High \(10 days\) to Low \(30 days\)|Mar 11|Apr 9|Apr 9|The value did not increase, so the system applies the later of Mar 11 and the recalculated RT date \(Mar 10 + 30 days = Apr 9\).|
|**Priority rating** increases: P3 \(30 days\) to P2 \(14 days\)|Mar 31|Mar 24|Mar 24|The priority became more urgent, so the system applies the earlier of Mar 31 and the recalculated RT date \(Mar 10 + 14 days = Mar 24\).|
|**Priority rating** decreases: P2 \(14 days\) to P3 \(30 days\)|Mar 15|Apr 9|Apr 9|The priority became less urgent, so the system applies the later of Mar 15 and the recalculated RT date \(Mar 10 + 30 days = Apr 9\).|

#### Recalculation with multiple fields

You can configure recalculation for more than one field, and each field has its own recalculation option. When more than one configured field changes, the system uses the option of the field that changed most recently. If the fields change at the same time, the system uses the option of the field with the highest precedence: **Risk rating** &gt; **Priority rating** &gt; **Assignment group**.

In the following example, the rule is configured with these options:

|Field|Recalculate option|
|-----|------------------|
|**Risk rating**|Apply new target date|
|**Priority rating**|Apply new target date, or keep existing if earlier|
|**Assignment group**|Apply new target date|

The **Target \(days\)** in each scenario comes from the remediation target rule that matches the finding after all the changes.

When the fields change on Mar 10, the system recalculates the RT date as follows:

|Fields that change at the same time|Option the system uses|Existing RT date|Recalculated RT date|RT date after recalculation|
|-----------------------------------|----------------------|----------------|--------------------|---------------------------|
|**Risk rating** and **Priority rating**|**Risk rating** has the highest precedence of the changed fields, so the system applies Apply new target date.|Mar 16|Mar 20 \(10 days\)|Mar 20|
|**Priority rating** and **Assignment group**|**Priority rating** has the highest precedence of the changed fields, so the system applies Apply new target date, or keep existing if earlier.|Mar 16|Mar 25 \(15 days\)|Mar 16|
|**Assignment group** only|**Assignment group** is the only field that changed, so the system applies Apply new target date.|Mar 16|Mar 25 \(15 days\)|Mar 25|

If the fields change at different times, the most recent change drives the recalculation, and the **Field change time** is the time of that change. Precedence applies only when the fields change at the same time. In the following examples, the same rule is used, and each change is saved separately.

An earlier field change, then a later one:

|Field change|Option the system uses|Existing RT date|Recalculated RT date|RT date after recalculation|
|------------|----------------------|----------------|--------------------|---------------------------|
|**Assignment group** changes on Mar 10. The finding has a Medium risk rating \(15 days\).|**Assignment group** is the only field that has changed, so the system applies Apply new target date.|Mar 16|Mar 25 \(Mar 10 + 15 days\)|Mar 25|
|**Risk rating** changes from Medium to High \(10 days\) on Mar 14.|**Risk rating** is the most recent change, so the system applies Apply new target date.|Mar 25|Mar 24 \(Mar 14 + 10 days\)|Mar 24|

A field with higher precedence changes first, and a field with lower precedence changes later:

|Field change|Option the system uses|Existing RT date|Recalculated RT date|RT date after recalculation|
|------------|----------------------|----------------|--------------------|---------------------------|
|**Risk rating** changes from Medium to High \(10 days\) on Mar 10.|**Risk rating** is the only field that has changed, so the system applies Apply new target date.|Mar 16|Mar 20 \(Mar 10 + 10 days\)|Mar 20|
|**Assignment group** changes on Mar 14. The finding has a High risk rating \(10 days\).|**Assignment group** is the most recent change, so the system applies Apply new target date, even though **Risk rating** has higher precedence.|Mar 20|Mar 24 \(Mar 14 + 10 days\)|Mar 24|

The system applies only the option of the field that wins. For example, **Risk rating** and **Assignment group** change at the same time. **Risk rating** is set to Apply new target date only if the column value increased. **Assignment group** is set to Apply new target date. The risk rating decreases. **Risk rating** wins, so the system applies its option and keeps the later date. It doesn’t apply the **Assignment group** option.

## Re-evaluate the remediation properties of the records in the Security Exposure Management Workspace

Evaluate the assignments, remediation target date, remediation tasks, exceptions, and risk score for a set of records \(VITs, AVITs, CVITs or TRs\) in the Security Exposure Management Workspace.

### Before you begin

Role required:

-   sn\_vul.vulnerability\_analyst, or sn\_vul.vulnerability\_admin for host vulnerable items \(VITs\)
-   sn\_vul.app\_sec\_manager for application vulnerable items \(AVITs\)
-   sn\_vul\_container.vulnerability\_analyst or sn\_vul\_container.vulnerability\_admin for container vulnerable items \(CVITs\)
-   sn\_vulc.admin for configuration test results \(CTRs\)

### About this task

Previously, applying rules to all records was necessary to obtain the latest assignments, remediation target dates, risk scores, and remediation tasks, which was time-consuming. Now, you can selectively evaluate and update these properties for specific records, reducing processing time. This update also allows for refining the remediation process based on the updated properties. Furthermore, evaluating exception rules for selected records is now possible, streamlining the process.

### Procedure

1.  Navigate to **Workspaces** &gt; **Security Exposure Management Workspace**.

2.  On the List page, open the Active or All list in one of the following lists:

    -   Host Vulnerable Items
    -   Application Vulnerable Items
    -   Container Vulnerable Items
    -   Configuration Test Results
3.  Select the check box of the desired records to updated only the selected records by selecting the Selected items option in the modal.

4.  Select the **Re-evaluate** button.

5.  In the Re-evaluate update remediation properties modal, select the properties that you want to update for the selected records.

<table id="choicetable_rdp_tfq_1cc"><thead><tr><th align="left" id="d446379e1851">

Field

</th><th align="left" id="d446379e1854">

Description

</th></tr></thead><tbody><tr><td id="d446379e1862">

**Record selection**

</td><td>

-   **Selected items**: Updates the selected records only.
-   **All items**: Updates all the records in the list.


</td></tr><tr><td id="d446379e1885">

**Assignments**

</td><td>

Updates the assignments in the **Assignment Group** field according to the latest Assignment Rules.

</td></tr><tr><td id="d446379e1897">

**Risk score**

</td><td>

Updates the risk score in the **Risk score** field as per the latest Risk Score Rules.

</td></tr><tr><td id="d446379e1910">

**Remediation tasks**

</td><td>

Updates the remediation tasks according to the latest Remediation task rules.

</td></tr><tr><td id="d446379e1921">

**Exceptions**

</td><td>

Updates the deferral status of the records according to the latest Exception rules.For more information on how the deferral status of the records is updated, see [Re-evaluating the exceptions for selected records in the Security Exposure Management Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/security-management/sem-exception-rules-scenarios.md).

</td></tr><tr><td id="d446379e1943">

**Remediation target date**

</td><td>

Updates the Remediation target date according to the latest Remediation Target Rules.

</td></tr></tbody>
</table>    **Note:** When you select a property, its dependent properties are selected automatically.

6.  Select **Apply**.


### Result

The properties are updated for the selected records. You can check the **Work notes** of the records for the previous and latest values of the updated remediation properties.

