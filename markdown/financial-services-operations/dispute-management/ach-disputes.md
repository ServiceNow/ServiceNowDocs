---
title: ACH disputes
description: ACH disputes are claims filed against automated clearing house \(ACH\) debits. Return reason codes and eligibility checks based on Nacha operating guidelines determine how each dispute is handled.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/dispute-management/ach-disputes.html
release: brazil
product: Dispute Management
classification: dispute-management
topic_type: concept
last_updated: "2026-11-05"
reading_time_minutes: 2
keywords: [ACH disputes, ACH return reason codes, Nacha operating guidelines, ODFI]
breadcrumb: [Non-card disputes, Dispute Management, Use, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# ACH disputes

ACH disputes are claims filed against automated clearing house \(ACH\) debits. Return reason codes and eligibility checks based on Nacha operating guidelines determine how each dispute is handled.

The Dispute Rules Content Pack for Nacha determines the return reason code and dispute category from the intake questionnaire responses. It also provides the return rules for each code: the time frame for filing a return, measured from the transaction's posting date, and whether a Written Statement of Unauthorized Debit \(WSUD\) is required. Agents check each disputed transaction against these rules, then decide whether to file a return, deny the customer, or follow up with the originating depository financial institution \(ODFI\).

When ServiceNow Otto for FSO is installed, AI agents assist with merchant analysis, Nacha eligibility checks, return recommendations, and communications with customers and ODFIs. The agent makes the final decision. AI-generated analysis may not always be accurate — review all recommendations before acting on them. For more information, see [ACH dispute AI agents overview](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/ach-agentic-ai-workflow.md).

An ACH dispute is handled at two levels:

-   Case processing covers creating the dispute case, reviewing intake, and closing the case. For details, see [ACH case processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/ach-case-processing.md).
-   Working a dispute covers investigating each disputed transaction, deciding on a final action, and settling with the customer. For details, see [ACH transaction processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/work-dispute-ach.md).

-   **[ACH case processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/ach-case-processing.md)**  
ACH case processing covers the work done on a dispute case as a whole, from opening the case and completing intake to closing it after every disputed transaction reaches a final outcome.
-   **[ACH transaction processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/work-dispute-ach.md)**  
Work on an ACH dispute case to review case information, verify that any outstanding tasks are completed, and resolve the dispute.

**Parent Topic:**[Non-card disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/managing-non-card-disputes.md)

