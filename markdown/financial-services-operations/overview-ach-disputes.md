---
title: ACH dispute processing
description: Dispute Management applies Nacha operating guidelines to categorize ACH disputes, check return eligibility, and resolve each transaction by filing a return, denying the customer, or following up with the originating bank.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/overview-ach-disputes.html
release: brazil
topic_type: concept
last_updated: "2026-11-05"
reading_time_minutes: 5
keywords: [ACH dispute process, ACH return reason codes, ACH return eligibility, WSUD, ODFI]
breadcrumb: [Dispute Management, Explore, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# ACH dispute processing

Dispute Management applies Nacha operating guidelines to categorize ACH disputes, check return eligibility, and resolve each transaction by filing a return, denying the customer, or following up with the originating bank.

When your customers dispute automated clearing house \(ACH\) debits, Dispute Management applies Nacha operating guidelines during intake and investigation. ACH disputes don't connect to a payment network. Agents file the ACH return outside the platform and use the dispute case to track the decision, settle with the customer, and communicate the outcome.

## How the ACH applications work together

Three applications support ACH disputes. For installation and setup, see [ACH dispute configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/configure-ach-disputes.md).

|Application|What it contributes to an ACH dispute|
|-----------|-------------------------------------|
|Financial Services Operations Core|Provides the customer, account, and transaction data that disputes are created from.|
|Financial Services Card Operations|Provides the dispute case, intake questionnaire, and playbook that agents and customers use for both card and ACH disputes.|
|[Dispute Rules Content Pack for Nacha](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-dispute-rules-content-pack-for-nacha.md)|Maps intake questionnaire responses to an ACH return reason code and dispute category. Provides the return rules for each code, including the time frame for filing a return and whether a Written Statement of Unauthorized Debit \(WSUD\) is required.|

You can also use optional applications. ServiceNow Otto for FSO adds AI agents that assist with investigation and communications. The [Dispute Content Pack for US Regulations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-dispute-content-pack-for-us-regulation.md) tracks provisional credit SLA due dates under Regulation E.

## How an ACH dispute moves through Dispute Management

1.  A customer, contributor, or dispute agent creates a dispute case, selects the disputed ACH transactions, and answers the intake questionnaire. A case can include more than one transaction only for Fraud disputes.
2.  The content pack derives the return reason code and dispute category.
3.  For Fraud and Authorization disputes, the system collects a WSUD from the customer. See [Return eligibility and the WSUD](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown).
4.  The agent investigates each disputed transaction by evaluating the merchant, checking return eligibility against Nacha operating guidelines, and reviewing a return recommendation. Depending on your financial institution's policy, the customer can receive provisional credit during the investigation.
5.  The agent decides on a final action: file the return, deny the customer, or follow up with the originating depository financial institution \(ODFI\). See [Final actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown).
6.  If the return is filed, the agent settles the payment with the customer and communicates the outcome.
7.  After every transaction reaches a final outcome, the agent records a resolution code and notes and closes the case.

Steps 1 through 3 and step 7 are case-level work, covered in [ACH case processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/ach-case-processing.md). Steps 4 through 6 happen for each transaction, covered in [ACH transaction processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/work-dispute-ach.md).

## Return eligibility and the WSUD

To be eligible for return, a disputed ACH transaction must meet the Nacha operating guidelines for its return reason code. These include the time frame for filing the return, measured from the transaction's posting date, and, for some codes, a signed WSUD. The Dispute Rules Content Pack for Nacha includes a knowledge base article that documents the guidelines for each supported code. For details on checking eligibility, see [Evaluate Nacha operating guidelines](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/fso-ach-evaluate-nacha.md).

For Fraud and Authorization disputes, how the WSUD is collected depends on who starts the dispute:

-   When a customer starts the dispute, the system creates a document verification task and sends the customer the WSUD to sign. The customer can't continue until the signed document is submitted.
-   When an agent or contributor starts the dispute, collecting the WSUD is optional. The system warns that the WSUD is outstanding, and the agent can continue after confirming.

## Final actions

|Final action|What happens next|
|------------|-----------------|
|File return|The agent files the ACH return outside the platform, settles the payment with the customer, and sends the customer a communication confirming the outcome.|
|Deny customer|The agent sends the customer a denial. If the customer accepts, the transaction is closed and any provisional credit is reversed. If the customer disagrees and provides supporting documents, the agent reviews them and then either files the return or denies the dispute again.|
|Follow up ODFI|The agent contacts the ODFI. If the ODFI accepts, the agent files the return. If the ODFI declines and provides supporting documents, the agent reviews them and then either denies the customer or files the return.|

## AI agents for ACH disputes

When ServiceNow Otto for FSO is installed, AI agents assess merchant credibility, check eligibility against Nacha operating guidelines, recommend a final action based on similar past disputes, and draft communications to customers and ODFIs. Their output is advisory, and the agent makes the final decision. Without ServiceNow Otto for FSO, agents complete these steps manually. For more information, see [ACH dispute AI agents overview](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/ach-agentic-ai-workflow.md).

**Related topics**  


[ACH dispute configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/configure-ach-disputes.md)

