---
title: Mastercard case processing
description: A Mastercard dispute case holds one or more disputed transactions and moves through intake, investigation, and closure.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/dispute-management/mastercard-case-processing.html
release: brazil
product: Dispute Management
classification: dispute-management
topic_type: concept
last_updated: "2026-11-05"
reading_time_minutes: 4
keywords: [create Mastercard dispute case, Mastercom claim, dispute intake review, close dispute case]
breadcrumb: [Mastercard disputes, Card disputes, Dispute Management, Use, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Mastercard case processing

A Mastercard dispute case holds one or more disputed transactions and moves through intake, investigation, and closure.

A dispute case holds one or more disputed transactions from a single account. Each case covers one dispute category, and only fraud cases can include more than one transaction. Case processing is work on the case as a whole. Investigation and chargeback happen for each transaction in [Managing disputes integrated with Mastercard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/work-on-disputes-integrated-with-mc.md).

When the Mastercard integration is enabled, intake connects to Mastercom. After the dispute reason is selected, the system retrieves each disputed transaction in Mastercom and creates a claim for it. The dispute questionnaire is then built from the Mastercom data for that claim.

## Case processing steps

1.  Open the case and complete the intake using one of the following channels.

    |Who|Channel|See|
    |---|-------|---|
    |Dispute agent or contributor|Workspace|[Create card case with workspace intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/create-card-case-with-workspace-intake.md)|
    |Cardholder|Customer or Consumer Service Portal|[Create a card disputes case request from the service portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/create-an-onboarding-request-from-the-service-catalog.md)|
    |Cardholder|Virtual Agent|[Submit a dispute case with Disputes intake via Virtual Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/submit-dispute-case-disputes-intake-via-virtual-agent.md)|

    During intake, the user selects the disputed transactions, answers questions that determine the dispute category and Mastercard reason code, completes the dispute questionnaire, uploads supporting documents, and submits the dispute. When a dispute agent opens a fraud case with more than one transaction, the agent also answers questions for each transaction.

    If the Mastercom lookup fails, the error appears on the next activity, and the agent can retry it.

2.  If a cardholder or contributor opened the case, a dispute agent reviews the intake and submits the case for investigation. See [Review a dispute from portal or workspace intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/review-a-dispute-from-cardholder-intake.md).

    Cases that a dispute agent opens skip this step and go directly to transaction processing.

3.  Cardholders can track the dispute's status in the portal. See [View the status of a request using the dispute tracker](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/view-the-status-of-a-request.md).
4.  The dispute agent works each transaction through investigation and chargeback. See [Managing disputes integrated with Mastercard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/work-on-disputes-integrated-with-mc.md).
5.  Dispute agents who view the case can get a high-level summary of actions taken in the case. See [Summarize an FSO case with case summarization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/summarize-case-using-now-assist-fso.md).
6.  After every transaction reaches a final outcome and all financial adjustments are complete, the dispute agent closes the case. See [Close a dispute](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/closure-dispute-case.md).

    For fraud cases, the Block and Reissue Card task must also be closed. This task is created when the case is submitted for investigation and can be closed at any time before closure.


-   **[Create a Mastercard card case with workspace intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/create-card-case-with-workspace-intake-mastercard.md)**  
Create a dispute case in Financial Services Operations Workspace when a cardholder disputes one or more Mastercard card transactions, so the transactions can be investigated and processed under Mastercard dispute rules.
-   **[Create a card disputes case request from the service portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/create-an-onboarding-request-from-the-service-catalog.md)**  
Create a card disputes case request from the Customer or Consumer Service Portals by navigating to the service catalog.
-   **[Submit a dispute case with Disputes intake via Virtual Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/submit-dispute-case-disputes-intake-via-virtual-agent.md)**  
Create a new dispute case using the Disputes intake via Virtual Agent skill in the ServiceNow Otto for Financial Services Operations \(FSO\) application. Customers can interact with a Virtual Agent chat, which collects and infers details from customer responses.
-   **[View the status of a request using the dispute tracker](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/view-the-status-of-a-request.md)**  
Track the progress of card disputes case requests using the dispute tracker.
-   **[Review a Mastercard dispute from cardholder intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/review-a-dispute-from-cardholder-intake-mastercard.md)**  
Review and adjust disputed transactions submitted through cardholder intake before a Mastercard dispute case moves to transaction processing.
-   **[Summarize an FSO case with case summarization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/summarize-case-using-now-assist-fso.md)**  
Generate a summary from the defined fields on the case record and quickly understand the case context by using the case summarization skill in the ServiceNow Otto for Financial Services Operations \(FSO\) application.
-   **[Close a dispute](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/closure-dispute-case.md)**  
After you have completed all tasks in a dispute case, you can add final details and close the case in the Closure playbook stage.

**Parent Topic:**[Mastercard disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/mastercard-disputes.md)

