---
title: Visa case processing
description: A Visa dispute case holds one or more disputed transactions and moves through intake, review, and closure. Understanding the case processing steps helps dispute agents and cardholders track progress from submission to resolution.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/dispute-management/visa-case-processing.html
release: brazil
product: Dispute Management
classification: dispute-management
topic_type: concept
last_updated: "2026-11-05"
reading_time_minutes: 4
keywords: [create Visa dispute case, dispute intake review, close dispute case]
breadcrumb: [Visa disputes, Card disputes, Dispute Management, Use, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Visa case processing

A Visa dispute case holds one or more disputed transactions and moves through intake, review, and closure. Understanding the case processing steps helps dispute agents and cardholders track progress from submission to resolution.

A dispute case holds one or more disputed transactions from a single account. Each case covers one dispute category, and only fraud cases can include more than one transaction. Case processing is work on the case as a whole. Investigation and chargeback happen for each transaction in [Visa transaction processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/work-on-a-dispute-case-integrated-with-visa.md).

During intake, the Dispute Rules Content Pack for Visa maps the questionnaire answers to a Visa dispute category and reason code.

## Steps to process a case

1.  Open the case and complete the intake using one of the following channels.

    |Who|Channel|See|
    |---|-------|---|
    |Dispute agent or contributor|Workspace|[Create card case with workspace intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/create-card-case-with-workspace-intake.md)|
    |Cardholder|Customer or Consumer Service Portal|[Create a card disputes case request from the service portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/create-an-onboarding-request-from-the-service-catalog.md)|
    |Cardholder|Virtual Agent|[Submit a dispute case with Disputes intake via Virtual Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/submit-dispute-case-disputes-intake-via-virtual-agent.md)|

    During intake, the cardholder or dispute agent selects the disputed transactions, answers questions that determine the dispute category and Visa reason code, completes the dispute questionnaire, uploads supporting documents, and submits the dispute. When a dispute agent opens the case, the agent also selects which associated Visa transactions to include in the dispute.

    If the Visa transaction lookup fails, the error appears on the next activity, and the agent can retry it.

2.  Cardholders who submitted through the portal can track the dispute's status. For more information, see [View the status of a request using the dispute tracker](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/view-the-status-of-a-request.md).
3.  If a cardholder or contributor opened the case, a dispute agent verifies the transactions, dispute reason, and questionnaire answers, then submits the case for investigation. See [Review a dispute from portal or workspace intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/review-a-dispute-from-cardholder-intake.md).

    Cases that a dispute agent opens skip this step and go directly to transaction processing.

4.  The dispute agent works each transaction through investigation and chargeback. See [Visa transaction processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/work-on-a-dispute-case-integrated-with-visa.md).
5.  Dispute agents who view the case can [summarize the case](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/summarize-case-using-now-assist-fso.md).
6.  After every transaction reaches a final outcome and all financial adjustments are complete, the dispute agent closes the case. See [Close a dispute](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/closure-dispute-case.md).

    For fraud cases, the Block and Reissue Card task must also be closed. This task is created when the case is submitted for investigation and can be closed at any time before closure.


-   **[Create a Visa card case with workspace intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/create-card-case-with-workspace-intake-visa.md)**  
Create a dispute case in Financial Services Operations Workspace when a cardholder disputes one or more Visa card transactions, so the transactions can be investigated and processed under Visa dispute rules.
-   **[Create a card disputes case request from the service portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/create-an-onboarding-request-from-the-service-catalog.md)**  
Create a card disputes case request from the Customer or Consumer Service Portals by navigating to the service catalog.
-   **[Submit a dispute case with Disputes intake via Virtual Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/submit-dispute-case-disputes-intake-via-virtual-agent.md)**  
Create a new dispute case using the Disputes intake via Virtual Agent skill in the ServiceNow Otto for Financial Services Operations \(FSO\) application. Customers can interact with a Virtual Agent chat, which collects and infers details from customer responses.
-   **[View the status of a request using the dispute tracker](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/view-the-status-of-a-request.md)**  
Track the progress of card disputes case requests using the dispute tracker.
-   **[Review a Visa dispute from cardholder intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/review-a-dispute-from-cardholder-intake-visa.md)**  
Review and adjust disputed transactions submitted through cardholder intake before a Visa dispute case moves to transaction processing.
-   **[Summarize an FSO case with case summarization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/summarize-case-using-now-assist-fso.md)**  
Generate a summary from the defined fields on the case record and quickly understand the case context by using the case summarization skill in the ServiceNow Otto for Financial Services Operations \(FSO\) application.
-   **[Close a dispute](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/closure-dispute-case.md)**  
After you have completed all tasks in a dispute case, you can add final details and close the case in the Closure playbook stage.

**Parent Topic:**[Visa disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/visa-disputes.md)

