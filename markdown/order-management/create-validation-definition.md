---
title: Create a custom validation definition
description: Provide a script that validates a context rule input or output in the decision table for a pricing or product eligibility matrix.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/create-validation-definition.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure matrix validation rules, Product pricing, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a custom validation definition

Provide a script that validates a context rule input or output in the decision table for a pricing or product eligibility matrix.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **Workspaces** &gt; **CRM Workspace**.

2.  Select the List icon \[Omitted image "list-outline-24.svg"\] Alt text:.

3.  Navigate to **Context Rule Management** &gt; **Validation Definitions**.

4.  Select **New**.

5.  In the **Script** field, enter the custom script that defines the error check, warning messages, and error messages for the validation.

6.  If the decision condition won’t be active by default, select **Inactivate decision condition**.

7.  Enter the **Name** of the validation definition.

8.  Select **Save**.

9.  Associate the custom definition to a rule matrix.

    1.  Navigate to **Context Rule Management** &gt; **Matrix Validations**.

    2.  Select **New**.

    3.  In the **Matrix type** field, select the rule matrix to which this custom validation definition applies.

10. Select **Save**.


