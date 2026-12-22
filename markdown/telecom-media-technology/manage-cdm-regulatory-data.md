---
title: Manage CDM regulatory bodies
description: Add and maintain the telecom regulatory authorities that customer disputes can be referred to, so that agents can record the referring body on a dispute.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/telecom-media-technology/manage-cdm-regulatory-data.html
release: brazil
topic_type: task
last_updated: "2026-11-05"
reading_time_minutes: 1
keywords: [customer dispute management, regulatory body, regulatory data]
breadcrumb: [Configure, Customer Dispute Management, Telecommunications, Media, and Technology \(TMT\)]
---

# Manage CDM regulatory bodies

Add and maintain the telecom regulatory authorities that customer disputes can be referred to, so that agents can record the referring body on a dispute.

## Before you begin

Role required: sn\_telco\_adr\_mgmt.admin

## About this task

When an agent selects **Regulatory** in the **Complaint submitted by** field during intake, the **Regulatory body name** field lists the records held in the CDM Regulatory Data table. Add the authorities that oversee your markets before agents register regulator-referred disputes.

## Procedure

1.  Navigate to the CDM Regulatory Data \(sn\_telco\_adr\_mgmt\_regulatory\_data\) table.

2.  Select **New**.

3.  Complete the regulatory body fields.

    |Field|Description|
    |-----|-----------|
    |**Name**|Name of the regulatory authority, as agents should see it on the dispute form.|
    |**Description**|What the authority oversees and the kinds of dispute it refers.|
    |**Country**|Country the authority operates in. Agents see the bodies that match the dispute location.|

4.  Select **Submit**.


## Result

The telecom regulatory body is available in the **Regulatory body name** field when an agent registers a dispute submitted by a regulator. Changes to this table are audited.

**Related topics**  


[Create a Customer Dispute Management case](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-media-technology/create-adr-case-record.md)

[Capture initiator details form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-media-technology/capture-initiator-details-form.md)

