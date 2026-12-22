---
title: Determination rule fields
description: Determination rule fields define when a rule runs, in what order, and what it does. The application also includes rules for the common attributes of an invoice.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/determination-rule-fields.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: reference
last_updated: "2026-11-26"
reading_time_minutes: 3
keywords: [determination rule fields]
breadcrumb: [Reference, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Determination rule fields

Determination rule fields define when a rule runs, in what order, and what it does. The application also includes rules for the common attributes of an invoice.

## Determination rule fields

The Determination rule table \(`sn_ap_apm_determination`\) extends the S2P custom configuration table, so it also includes the inherited fields.

|Field|Description|
|-----|-----------|
|**Name**|Name of the rule. The name appears in the audit messages for the rule.|
|**Description**|Plain-language explanation of what the rule does.|
|**Active**|Option to include the rule when determinations run. Inactive rules are skipped.|
|**Order**|Number that sets when the rule runs relative to other rules, from the lowest number to the highest.|
|**Target object**|Table that the rule applies to, for example the invoice table or the invoice line table.|
|**Trigger conditions**|Condition that an invoice or invoice line must meet for the rule to run, for example the channel the invoice was received through.|
|**Config script**|Script that derives the values and returns the result, including the audit messages.|
|**Updates other entity**|Option that indicates that the rule updates a table other than the target object.|

## Determination field rule map fields

|Field|Description|
|-----|-----------|
|**Determination**|The determination rule that the map entry belongs to.|
|**Table**|Table that contains the field.|
|**Field**|Field that the rule populates or depends on.|
|**Relationship type**|Relationship of the rule to the field: Populates, when the rule sets the field, or Depends on, when the rule needs the field to run.|

**Parent Topic:**[Accounts Payable Operations reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/acc-pay-reference.md)

**Related topics**  


[Accounts Payable Operations properties]()

[Create New Invoice Line form]()

[Case exclusion reference fields]()

[Create invoice cost allocation form]()

[Outbound cost allocation staging table]()

[Distribution set form]()

[Create New Invoice case form]()

[Create New Invoice task form]()

[Invoice processing case form]()

[Tax lines]()

[Invoice exception form]()

[Request Help form]()

[Data required for invoice processing]()

[Invoice exception definition form]()

[Approval Rule form]()

[Approval Plan form]()

[Jurisdictions main table]()

[Accounts Payable Operations glossary]()

