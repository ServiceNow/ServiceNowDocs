---
title: Components installed with Dispute Rules Content Pack for Visa
description: Several types of components are installed with the installation of the Dispute Rules Content Pack for Visa plugin.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/components-installed-with-dispute-rules-content-pack-for-visa.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Visa disputes reference, Dispute Management, Reference, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Components installed with Dispute Rules Content Pack for Visa

Several types of components are installed with the installation of the Dispute Rules Content Pack for Visa plugin.

**Note:** The Dispute Rules Content Pack for Visa application is dependent on the Financial Services Card Operations application.

## Plugins

|Plugin|Description|
|------|-----------|
|Financial Services Card Operations \[com.sn\_bom\_credit\_card\]|Enables quick processing of credit card applications and card transaction disputes.|

## Tables installed

<table id="table_f2h_prv_s1c"><thead><tr><th>

Table

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Dispute Intake

 \[sn\_bom\_credit\_card\_dispute\_intake\]

</td><td>

Stores all Visa Dispute Questionnaire questions and responses. Extends the Intake Form \[sn\_evnt\_inq\_qtn\] table.

</td></tr><tr><td>

Cardholder Dispute Intake

 \[sn\_bom\_credit\_card\_cardholder\_dispute\_intake\]

</td><td>

Stores Visa Dispute Questionnaire questions and responses submitted by consumers, such as a dispute playbook on a service portal. See [Dispute Intake in Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/creating-an-onboarding-case-with-dispute-playbook-for-portal.md) for more information. Extends the Dispute Intake \[sn\_bom\_credit\_card\_dispute\_intake\] table.

</td></tr></tbody>
</table>## Dispute decision tables

The following table lists the decision tables used in Dispute Rules Content Pack for Visa.

<table id="table_u14_5q2_5cc"><thead><tr><th>

Decision table

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Visa Chargeback Eligibility Rules Subflow Mapping

</td><td>

Determines which chargeback eligibility subflow to call.

</td></tr><tr><td>

Determine chargeback dispute reason code 

</td><td>

Determines the chargeback reason code for Visa disputes based on the case categorization and the responses to the following questions:-   What is incorrect about this transaction? 
-   This dispute is due to?

</td></tr></tbody>
</table>For more information on the Decision tables that provide the logic for processing card disputes, see [Dispute decision tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-decision-tables.md)

## Tables referenced by chargeback eligibility rules

**Note:** The tables in this section aren't installed by the Dispute Rules Content Pack for Visa application. They are owned by other applications that the Dispute Rules Content Pack for Visa application depends on. See [Tables installed](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/components-installed-with-dispute-rules-content-pack-for-visa.md) for the tables this application installs.

<table id="table_cbrules_tbl_ref"><thead><tr><th>

Table

</th><th>

Owning application

</th><th>

Role in chargeback eligibility rules

</th></tr></thead><tbody><tr><td>

Card Transaction

 \[sn\_bom\_card\_transaction\]

</td><td>

Financial Services Operations Core \[sn\_bom\]

</td><td>

The core financial transaction record. Nearly every eligibility rule evaluates fields on this table, including authorization amounts, settlement amounts, and merchant details.

</td></tr><tr><td>

Disputes Transaction

 \[sn\_bom\_credit\_card\_disputes\_transaction\]

</td><td>

Financial Services Card Operations \[sn\_bom\_credit\_card\]

</td><td>

The per-transaction dispute record. This is the entry point every chargeback eligibility rule evaluates against.

</td></tr><tr><td>

Dispute Intake

 \[sn\_bom\_credit\_card\_dispute\_intake\]

</td><td>

Financial Services Card Operations \[sn\_bom\_credit\_card\]

</td><td>

Dispute intake questionnaire responses. Decision-table conditions reference this table directly to determine eligibility based on the agent's or customer's answers.

</td></tr><tr><td>

Cardholder Dispute Intake

 \[sn\_bom\_credit\_card\_cardholder\_dispute\_intake\]

</td><td>

Financial Services Card Operations \[sn\_bom\_credit\_card\]

</td><td>

Portal-submitted dispute intake questionnaire responses. Extends the Dispute Intake table.

</td></tr></tbody>
</table>**Parent Topic:**[Visa disputes reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/visa-disputes-reference.md)

