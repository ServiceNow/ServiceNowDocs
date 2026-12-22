---
title: Components installed with Dispute Rules Content Pack for Mastercard
description: Several types of components are installed with the installation of the Dispute Rules Content Pack for Mastercard plugin, including tables.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/components-installed-with-dispute-rules-content-pack-for-mastercard.html
release: brazil
topic_type: reference
last_updated: "2026-11-05"
reading_time_minutes: 1
breadcrumb: [Mastercard disputes reference, Dispute Management, Reference, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Components installed with Dispute Rules Content Pack for Mastercard

Several types of components are installed with the installation of the Dispute Rules Content Pack for Mastercard plugin, including tables.

## Plugins

**Note:** The Dispute Rules Content Pack for Mastercard application is dependent on the Financial Services Card Operationsapplication.

|Plugin|Description|
|------|-----------|
|Financial Services Card Operations \[com.sn\_bom\_credit\_card\]|Enables quick processing of credit card applications and card transaction disputes, including the dispute intake questionnaire.|

## Tables installed

**Note:** The Dispute Rules Content Pack for Mastercard application uses the same data model as the Financial Services Card Operations application. Mastercard-specific content, such as decision tables, chargeback rules, chargeback flows, and actions are provided in the Dispute Rules Content Pack for Mastercard application.

|Table|Description|
|-----|-----------|
|Mastercard Chargeback Reason Code Message \[sn\_bom\_mcard\_cp\_mastercard\_chargeback\_reason\_codes\]|Contains the Mastercard chargeback reason codes and associated messages.|

## Dispute decision tables

The following table lists the decision tables used in Dispute Rules Content Pack for Mastercard.

|Decision table|Description|
|--------------|-----------|
|Mastercard Chargeback Eligibility Rules Subflow Mapping|Determines which chargeback eligibility subflow to call, based on the reason code and dispute category.|
|Determine Mastercard chargeback dispute reason code message|Determines the chargeback reason code for Mastercard disputes based on the case categorization and the responses to the dispute intake questionnaire.|

For more information on the decision tables that provide the logic for processing card disputes, see [Dispute decision tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-decision-tables.md).

