---
title: Dispute reason codes in Dispute Rules Content Pack for Nacha
description: Dispute Rules Content Pack for Nacha includes ACH return reason codes and the predefined logic to determine whether the codes apply to a disputed transaction.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/dispute-reason-codes-dispute-rules-content-pack-for-nacha.html
release: brazil
topic_type: reference
last_updated: "2026-12-09"
reading_time_minutes: 2
breadcrumb: [Dispute Rules Content Pack for Nacha reference, ACH disputes reference, Dispute Management, Reference, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Dispute reason codes in Dispute Rules Content Pack for Nacha

Dispute Rules Content Pack for Nacha includes ACH return reason codes and the predefined logic to determine whether the codes apply to a disputed transaction.

Dispute Rules Content Pack for Nacha includes 10 reason codes and the predefined logic to determine if the codes apply to a disputed transaction. One decision table, NACHA - Determine Chargeback Reason Code and Dispute Category, evaluates all 10 reason codes.

|Reason code|Title|Timeframe|WSUD required|
|-----------|-----|---------|-------------|
|R05|Unauthorized Consumer Debit using Corporate SEC Code|60 days|Yes|
|R06|ODFI Requested Return|Not defined, determined by ODFI and RDFI|No|
|R07|Customer Revoked Authorization|60 days|Yes|
|R10|Originator not known and/or not authorized to Debit Receiver’s Account|60 days|Yes|
|R11|Customer advises not within Authorization Terms|60 days|Yes|
|R24|Duplicate Entry|2 banking days|No|
|R29|Not Authorized by Corporate Customer|2 banking days|No|
|R31|Permissible Return \(CCD and CTX only\)|Not defined, determined by the ODFI and RDFI|No|
|R37|Source Document Presented|60 days|Yes|
|R39|Improper Source Document|2 banking days|No|

## Reason code and eligibility components

The following components determine the reason code for an ACH dispute and support the evaluation of whether the transaction is eligible for return. For an overview of the process, see .

|Component|Type|Purpose|
|---------|----|-------|
|Determine Reason Code and Category Subflow by Network ID|Decision table|Provided by Financial Services Card Operations. For ACH transactions, runs the NACHA - Determine Chargeback Reason Code and Dispute Category subflow.|
|NACHA - Determine Chargeback Reason Code and Dispute Category|Subflow|Calculates the number of weekdays from the transaction's posting date to the date the dispute transaction was created, evaluates the decision table, and records the reason code and dispute category on the dispute intake, the dispute case, and the dispute transaction.|
|NACHA - Determine Chargeback Reason Code and Dispute Category|Decision table|Evaluates the questionnaire answers and the elapsed weekdays against the rules for the 10 reason codes. If the time frame for the matching reason code has passed, no reason code is assigned.|
|Evaluate NACHA Operating Guidelines|Dispute task|Provided by Financial Services Card Operations. Evaluates whether the transaction is eligible for return by using the time frame and WSUD requirement for the reason code. When ServiceNow Otto for FSO is installed, an AI agent performs the evaluation. Otherwise, the dispute agent records the outcome.|

**Parent Topic:**[Dispute Rules Content Pack for Nacha reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-rules-content-pack-nacha-reference.md)

