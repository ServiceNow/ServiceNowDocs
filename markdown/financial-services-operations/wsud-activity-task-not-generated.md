---
title: Customer Signature Required activity not displaying or WSUD verification task not getting generated
description: This reference topic provides troubleshooting steps to resolve the Customer Signature Required activity not appearing in the playbook. It also resolves the Written Statement for Unauthorized Debit \(WSUD\) document verification task not being generated.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/wsud-activity-task-not-generated.html
release: brazil
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [WSUD Troubleshooting, ACH disputes reference, Dispute Management, Reference, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Customer Signature Required activity not displaying or WSUD verification task not getting generated

This reference topic provides troubleshooting steps to resolve the Customer Signature Required activity not appearing in the playbook. It also resolves the Written Statement for Unauthorized Debit \(WSUD\) document verification task not being generated.

## Condition

The **Customer Signature Required** activity doesn't display in the playbook, or the WSUD document verification task isn't generated.

## Remedy

## Procedure

1.  Verify that a dispute was created for at least one Debit transaction.

2.  Ensure the [Dispute Rules Content Pack for Nacha](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-dispute-rules-content-pack-for-nacha.md) is installed.

3.  Verify whether the reason code is eligible for WSUD.

4.  Confirm that a Contact was provided while creating the case for an Account.


**Parent Topic:**[Written Statement for Unauthorized Debit \(WSUD\) Troubleshooting](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/wsud-troubleshooting-reference.md)

