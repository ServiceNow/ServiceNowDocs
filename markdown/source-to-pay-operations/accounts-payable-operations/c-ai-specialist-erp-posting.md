---
title: ERP posting by the Accounts Payable Invoicing AI Specialist
description: The Accounts Payable Invoicing AI Specialist posts each approved invoice to your ERP system without waiting for a response.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/c-ai-specialist-erp-posting.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: concept
last_updated: "2026-11-30"
reading_time_minutes: 4
keywords: [ERP posting, AI Invoice worker, ERP integration status, outbound staging tables]
breadcrumb: [Use, LUX Workspace for Accounts Payable Operations, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# ERP posting by the Accounts Payable Invoicing AI Specialist

The Accounts Payable Invoicing AI Specialist posts each approved invoice to your ERP system without waiting for a response.

Posting is the last stage of an invoice case that the Accounts Payable Invoicing AI Specialist processes. After the invoice is approved, the AI Invoice worker calls its ERP processing tools to post the invoice to the ERP system. The ERP system can take seconds or hours to respond, so the Accounts Payable Invoicing AI Specialist sends the invoice and returns control immediately. It doesn't wait for the ERP response.

## How the Accounts Payable Invoicing AI Specialist sends an invoice to the ERP

The Accounts Payable Invoicing AI Specialist posts an invoice only when the invoice is approved and isn't already posted. It also checks that a valid ERP source is set for the invoice. If no valid ERP source is set, the invoice isn't posted.

When the invoice is eligible, the Accounts Payable Invoicing AI Specialist completes the following actions:

1.  Sets the ERP integration status of the invoice to In progress.
2.  Copies the invoice header to the outbound invoice staging table. The header is required. If the header can't be staged, the ERP integration status is set to Failed, and the invoice doesn't stay in progress.
3.  Copies the invoice lines to their outbound staging tables. If one of these records can't be staged, the Accounts Payable Invoicing AI Specialist continues with the rest.

The ERP integration sends the staged records to the ERP system. The invoice and invoice line records keep the same structure for every ERP source. For more information about the staging tables, see [Outbound staging tables for Accounts Payable Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/source-to-pay-integration-framework/outbound-staging-tables-for-apo.md).

## How the Accounts Payable Invoicing AI Specialist handles the ERP response

When the ERP responds, the AI Invoice worker starts again and calls the ERP response handler tool. The tool acts only after the outbound invoice and all of its outbound lines have a response.

The tool then completes one of the following actions:

-   **The ERP posted the invoice**

    The tool copies the ERP number and ERP posting date to the invoice, and the ERP line number to each invoice line. It sets the ERP integration status to Success. When all lines qualify, the invoice and its lines move to Pending payment.

-   **The ERP rejected the invoice**

    The tool sends every failed record to the ERP Error Interpreter skill, which explains each error in plain language, classifies it, and recommends the steps to resolve it. For more information about how the skill interprets and classifies errors, see [ERP Error Interpreter skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/c-erp-error-interpreter.md).


## Automatic retries and integration error tasks

The Accounts Payable Invoicing AI Specialist retries the posting automatically only when the ERP Error Interpreter classifies every failed record as a temporary failure. Temporary failures include a connection timeout or a temporarily unavailable ERP service. For retry settings, see [ERP posting retry settings and correctable fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/r-erp-posting-settings.md).

The Accounts Payable Invoicing AI Specialist creates one integration error task for the invoice in the following cases:

-   At least one failed record isn't a temporary failure, for example a missing line amount or a closed posting period.
-   The maximum number of retries is reached.
-   A retry can't be scheduled.

The integration error task describes each failed record in plain language, lists the recommended steps, and names the invoice fields to correct. The invoice case appears on the home page in Top priorities as **Fix posting error**, with the status Posting blocked. To act on the task, see [Resolve an ERP posting error on an invoice case](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/t-resolve-erp-posting-error.md).

**Note:**

An error isn't retried when its classification requires a person to act. A retry would fail again for the same reason.

## Posting again after a correction

When you mark an integration error task complete, the system closes the task and moves the invoice back to Received. The Accounts Payable Invoicing AI Specialist then reruns only the checks that the corrected fields affect, and it posts the invoice again from its current values. It doesn't resend the earlier payload.

## Example: an ERP timeout on invoice INV0001066

Invoice INV0001066, 20,000.00 USD, is approved and sent to the ERP. The ERP connection times out for the header, and the ERP service is unavailable for both lines. The ERP Error Interpreter classifies all three records as temporary failures, so the Accounts Payable Invoicing AI Specialist retries the posting. Even if on retrying we get temporary or transient failures and all re-try attempts are exhausted, the Accounts Payable Invoicing AI Specialist creates integration error task FINTSK0001013. The case INVC0001086 appears in Top priorities as Fix posting error. The task recommends retrying the posting and escalating to your administrator if the error persists.

