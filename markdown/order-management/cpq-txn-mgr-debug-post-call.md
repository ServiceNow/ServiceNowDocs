---
title: Debug a POST integration call
description: Use the Integration Admin interface to test the transformation for a transaction and check the result in Postman when a POST call does not work as expected.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/cpq-txn-mgr-debug-post-call.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 1
breadcrumb: [ServiceNow Quote Experience Integration - POST, ServiceNow CPQ with other apps, Integrate, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Debug a POST integration call

Use the Integration Admin interface to test the transformation for a transaction and check the result in Postman when a POST call does not work as expected.

## Before you begin

The POST integration must exist. For instructions, see [Create a POST integration to write data to Salesforce](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-post-integration.md).

You need the ID of the transaction for which the integration is not working.

Role required:

## Procedure

1.  Copy the transaction ID, paste it in the Transaction ID box, and then click **Fetch JSON**.

    \[Omitted image "cpq-txn-mgr-integration-post-debug-1.png"\] Alt text: ServiceNow Quote Experience Setup

    The application populates the Sample Transaction JSON box.

    \[Omitted image "cpq-txn-mgr-integration-post-debug-2.png"\] Alt text: ServiceNow Quote Experience Setup

2.  Click **Run Transformation**.

    This processes the transaction information in the Sample Transaction JSON box through the transformation logic. The result can be tested in Postman.

    For more information about setting up Postman to work with your Salesforce org, see [Connect Postman to Salesforce](https://quickstarts.postman.com/guide/connect-postman-to-salesforce/index.html).

    \[Omitted image "cpq-txn-mgr-integration-post-debug-3.png"\] Alt text: ServiceNow Quote Experience Setup


## Result

The transformation output for the transaction is available to test in Postman.

**Related topics**  


[Create a POST integration to write data to Salesforce](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-post-integration.md)

[Create a rule that removes hyphens from line reference IDs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-remove-hyphens-rule.md)

