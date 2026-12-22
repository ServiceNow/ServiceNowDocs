---
title: Close a claim case
description: Close the claim case when you've completed the claimed refund process.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/financial-services-payment-operations/close-claim-case.html
release: brazil
product: Financial Services Payment Operations
classification: financial-services-payment-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Managing payment claims and debit approvals, Manage payment operations, Banking, Use, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Close a claim case

Close the claim case when you've completed the claimed refund process.

## Before you begin

Ensure that the claim customer has accepted the notification for the refund completion.

Role required: sn\_bom\_payment.claim\_agent or sn\_bom\_payment.claim\_agent\_connector

## About this task

If there's a Customer or Consumer Service Portal for customers, they get a notification for the refund completion on the portal from where they can choose to accept or reject the resolution. If the customer accepts the refund completion on the portal, the case state automatically changes to Closed. For more information, see [Accept or reject a case solution from the Consumer Service Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/resolve-cases-consumer-portal.md).

**Note:** To use the Consumer Service Portal, activate the Consumer Service Portal plugin \(com.glide.service-portal.consumer-portal\).

## Procedure

1.  Navigate to **All** &gt; **Financial Services Operations** &gt; **Workspace**.

2.  Select the lists icon \(\[Omitted image "inline-data-vis-96px-list.png"\] Alt text: lists icon\).

3.  In the **Lists** tab, under **Claims**, click **Assigned to me**.

4.  In the list, click the case that you want to open.

5.  In the **Actual treatment** field, select the treatment type for the claim.

6.  Click **Close**.


## Result

A pre-configured email about the case closure is sent to the claim customer.

**Parent Topic:**[Managing payment claims and debit approvals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/financial-services-payment-operations/managing-payment-claims.md)

