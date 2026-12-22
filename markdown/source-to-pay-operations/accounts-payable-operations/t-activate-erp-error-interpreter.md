---
title: Activate the ERP Error Interpreter skill
description: Activate the ERP Error Interpreter skill so that the Accounts Payable Invoicing AI Specialist can explain ERP posting errors in plain language and retry the postings that failed for temporary reasons.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/t-activate-erp-error-interpreter.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: task
last_updated: "2026-11-30"
reading_time_minutes: 1
keywords: [ERP Error Interpreter, activate skill, Now Assist Admin]
breadcrumb: [ERP Error Interpreter skill, Use, LUX Workspace for Accounts Payable Operations, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Activate the ERP Error Interpreter skill

Activate the ERP Error Interpreter skill so that the Accounts Payable Invoicing AI Specialist can explain ERP posting errors in plain language and retry the postings that failed for temporary reasons.

## Before you begin

Role required: admin

## About this task

The skill is inactive by default. While it's inactive, the Accounts Payable Invoicing AI Specialist doesn't retry failed postings, and the integration error task shows the raw ERP error instead of a plain-language explanation. For more information about the skill and how the Accounts Payable Invoicing AI Specialist uses it, see [ERP Error Interpreter skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/c-erp-error-interpreter.md).

## Procedure

1.  Navigate to **All** &gt; **Now Assist Admin** &gt; **Skills**.

2.  Select the **Common Finance &amp; Supply Chain features** group, and then select the **Error Interpreter** skill family.

3.  For the **ERP Error Interpreter** skill, select **Activate skill**.

4.  Review the settings on each page of the skill wizard, and select **Save and continue** to move to the next page.

5.  Review your choices and select **Activate**.


## Result

The skill is active. When the ERP rejects an invoice, the Accounts Payable Invoicing AI Specialist sends the failed records to the skill and uses its classification to retry the posting or to create an integration error task.

