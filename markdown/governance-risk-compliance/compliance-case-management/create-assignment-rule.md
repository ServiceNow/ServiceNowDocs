---
title: Create an assignment rule
description: Create an assignment rule and apply it to a compliance case type or request type by using the Compliance Case Management application. By using an assignment rule, you can determine the appropriate person or group to handle a compliance case.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/compliance-case-management/create-assignment-rule.html
release: brazil
product: Compliance Case Management
classification: compliance-case-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Create a case type, Configure, Compliance Case Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Create an assignment rule

Create an assignment rule and apply it to a compliance case type or request type by using the Compliance Case Management application. By using an assignment rule, you can determine the appropriate person or group to handle a compliance case.

## Before you begin

Role required: sn\_comp\_case.compliance\_case\_admin

## About this task

You can create an assignment rule to assign the case or request to a user or group by the pre-defined conditions.

When you save a case type or request type, the **Assignment Rules** related list shows the default assignment rule for its table. The default rule has no conditions, so it applies to every case type or request type that uses the table. Create an assignment rule to assign cases or requests of a specific type to a particular user or group.

## Procedure

1.  Define assignment rules for case types and request types.

    |Option|Action|
    |------|------|
    |**For case types**|Navigate to **All** &gt; **Compliance Case Management** &gt; **Case types**.|
    |**For request types**|Navigate to **All** &gt; **Compliance Case Management** &gt; **Request types**.|

2.  Open a case or request type from the list.

3.  On the record, select **Assignment Rules**.

4.  Select **New**.

5.  On the form, fill in the fields.

    For a description of the field values on the Assignment Rule form, see [Assignment Rule form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/assignment-rule-form.md).

6.  Select **Submit**.


-   **[Assignment Rule form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/assignment-rule-form.md)**  
Use the Assignment Rule form to define the case assignment rules in the Compliance Case Management application.

**Parent Topic:**[Create a case type](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/create-case-type.md)

