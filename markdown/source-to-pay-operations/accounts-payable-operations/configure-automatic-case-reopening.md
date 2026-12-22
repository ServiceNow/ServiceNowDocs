---
title: Configure automatic reopening of invoice inquiry cases
description: Turn on automatic reopening, set the reopen window, and set the maximum number of reopenings so that email replies to closed invoice inquiry cases reopen the case or create a linked case.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/configure-automatic-case-reopening.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 1
breadcrumb: [Automatic reopening of invoice inquiry cases, Invoice inquiry cases, Using Invoice Case Management, Use, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Configure automatic reopening of invoice inquiry cases

Turn on automatic reopening, set the reopen window, and set the maximum number of reopenings so that email replies to closed invoice inquiry cases reopen the case or create a linked case.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **Accounts Payable Operations** &gt; **Properties**.

    The Accounts Payable Operations properties page appears.

2.  Select **Reopen closed cases from email replies** to turn on automatic reopening.

    This property is off by default. When it is off, replies to closed cases never reopen a case or create a linked case.

3.  In the **Reopen window \(hours\)** field, enter the number of hours after a case closes during which a reply reopens the case.

    The default value is 72. A reply that arrives after this window creates a linked case.

4.  In the **Maximum re-openings** field, enter the maximum number of times that replies can reopen a case.

    The default value is 5. After a case reaches this number, replies create a linked case.

5.  Select **Save**.


## Result

The application applies the new values to email replies that it receives from now on. Cases that closed earlier use the new values when their next reply arrives.

**Parent Topic:**[Automatic reopening of invoice inquiry cases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/automatic-reopen-of-invoice-inquiry-cases.md)

