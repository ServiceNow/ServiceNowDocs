---
title: Configure the invoice inquiry case reopen rule
description: Turn on the reopen rule and set the reopen window and the maximum number of reopenings for invoice inquiry cases.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/configure-inquiry-case-reopen-rule.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 1
keywords: [reopen case, reopen window, system properties]
breadcrumb: [Components installed with Accounts Payable Invoice Processing, Install Accounts Payable Invoice Processing, Configure, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Configure the invoice inquiry case reopen rule

Turn on the reopen rule and set the reopen window and the maximum number of reopenings for invoice inquiry cases.

## Before you begin

Role required: admin

## About this task

The reopen rule is turned off by default. When it is turned off, a reply to a closed invoice inquiry case doesn't reopen the case.

## Procedure

1.  Navigate to **All** &gt; **System Properties** &gt; **All Properties**.

2.  In the **Name** search field, enter **sn\_ap\_cm.reopen** and press Enter.

    The list shows the three reopen properties.

3.  Turn on the reopen rule.

    1.  Open the **sn\_ap\_cm.reopen\_from\_email\_enabled** property.

    2.  In the **Value** field, enter `true`.

    3.  Select **Update**.

4.  Change the reopen window.

    1.  Open the **sn\_ap\_cm.reopen\_window\_hours** property.

    2.  In the **Value** field, enter the number of hours.

        Enter a whole number of 1 or more. The default is 72.

    3.  Select **Update**.

5.  Change the maximum number of reopenings.

    1.  Open the **sn\_ap\_cm.reopen\_max\_count** property.

    2.  In the **Value** field, enter the maximum number.

        Enter a whole number of 1 or more. The default is 5.

    3.  Select **Update**.


## Result

Replies to closed invoice inquiry cases reopen the case or create a linked case based on your settings. The new values apply to the next email reply that the application processes.

**Related topics**  


[Automatic reopening of invoice inquiry cases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/reopen-inquiry-cases-from-email.md)

[Invoice inquiry case reopen properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/inquiry-case-reopen-properties.md)

