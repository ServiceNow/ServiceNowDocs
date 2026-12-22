---
title: Configure the Process inbound invoices scheduled job
description: Change how often the Process inbound invoices scheduled job runs and how long an imported invoice waits before the job processes it, so that invoices from your ERP integration are ready for processing when you need them.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/t-configure-process-inbound-invoices-job.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 1
keywords: [Process inbound invoices, scheduled job, inbound invoice, invoice integration]
breadcrumb: [Configure, LUX Workspace for Accounts Payable Operations, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Configure the Process inbound invoices scheduled job

Change how often the Process inbound invoices scheduled job runs and how long an imported invoice waits before the job processes it, so that invoices from your ERP integration are ready for processing when you need them.

## Before you begin

Role required: admin

## About this task

Invoices that your ERP integration imports are created in the Draft state. The Process inbound invoices scheduled job checks these invoices. When an invoice has at least one invoice line and all of its mandatory fields are filled, the job changes the status of the invoice to Received.

By default, the job is active, runs every 30 minutes, and processes only the imported invoices that were created at least 30 minutes earlier.

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Scheduled Jobs**.

2.  Open the **Process inbound invoices** record.

3.  Verify that the **Active** check box is selected.

4.  In the **Run** field, verify that **Periodically** is selected.

5.  In the **Repeat interval** field, enter how often you want the job to run.

    The default is 30 minutes.

6.  In the **Run this script** field, replace `gs.beginningOfLast30Minutes()` with the method for the invoice age that you want.

    For example, to process imported invoices that were created at least 15 minutes earlier, use `gs.beginningOfLast15Minutes()`. To use one hour, use `gs.beginningOfLastHour()`. Don't change the rest of the script.

    **Note:** When you change the script, the record is customized, and upgrades no longer update it.

7.  Select **Update**.


## Result

The job runs at the new interval and processes the imported invoices that are older than the age that you set.

