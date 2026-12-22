---
title: ACH case processing
description: ACH case processing covers the work done on a dispute case as a whole, from opening the case and completing intake to closing it after every disputed transaction reaches a final outcome.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/dispute-management/ach-case-processing.html
release: brazil
product: Dispute Management
classification: dispute-management
topic_type: concept
last_updated: "2026-11-05"
reading_time_minutes: 3
keywords: [create ACH dispute case, WSUD, dispute intake review, close dispute case]
breadcrumb: [ACH disputes, Non-card disputes, Dispute Management, Use, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# ACH case processing

ACH case processing covers the work done on a dispute case as a whole, from opening the case and completing intake to closing it after every disputed transaction reaches a final outcome.

A dispute case holds one or more disputed transactions from a single account. Each case covers one dispute category, and only fraud cases can include more than one transaction. A case can't include both ACH and card transactions. Case processing is work on the case as a whole. Investigation and the final action happen for each transaction in [ACH transaction processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/work-dispute-ach.md).

During intake, the Dispute Rules Content Pack for Nacha maps the questionnaire answers to an ACH \(Automated Clearing House\) return reason code and dispute category.

## Steps to process a case

1.  Open the case and complete the intake using one of the following channels.

    |Who|Channel|See|
    |---|-------|---|
    |Dispute agent or contributor|Workspace|[Create non card case with workspace intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/create-non-card-case-with-workspace-intake.md)|
    |Customer|Customer or Consumer Service Portal|[Create a non-card disputes case request from the service portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/create-a-non-card-case-service-portal.md)|

    During intake, the customer or agent selects the disputed ACH transactions, answers questions that determine the dispute category and return reason code, completes the dispute questionnaire, uploads supporting documents, and submits the dispute.

    For Fraud and Authorization disputes, intake also collects a Written Statement of Unauthorized Debit \(WSUD\). A customer must sign and submit the WSUD before continuing. An agent or contributor can continue without it after confirming a warning.

2.  If a customer or contributor opened the case, a dispute agent verifies the transactions, dispute reason, and questionnaire answers, then submits the case for investigation. See [Review a dispute from portal or workspace intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/review-a-dispute-from-cardholder-intake.md).

    If the agent adds transactions during review, the system reissues the WSUD to the customer. Cases that a dispute agent opens skip this step and go directly to transaction processing.

3.  Customers who submitted through the portal can track the dispute status. See [View the status of a request using the dispute tracker](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/view-the-status-of-a-request.md).
4.  The dispute agent works each transaction through investigation and a final action. See [ACH transaction processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/work-dispute-ach.md).
5.  Dispute agents who view the case can generate a high-level summary of actions taken. See [Summarize an FSO case with case summarization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/summarize-case-using-now-assist-fso.md).
6.  After every transaction reaches a final outcome and any provisional credit is converted or reversed, the dispute agent closes the case. See [Close a dispute](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/closure-dispute-case.md).

-   **[Create non card case with workspace intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/create-non-card-case-with-workspace-intake.md)**  

-   **[Create a non-card disputes case request from the service portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/create-a-non-card-case-service-portal.md)**  
Create a non-card disputes case request from the Customer or Consumer Service Portals by navigating to the service catalog.
-   **[Review an ACH dispute from cardholder intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/review-a-dispute-from-cardholder-intake-ach.md)**  
Review and adjust disputed transactions submitted through cardholder intake before an ACH dispute case moves to transaction processing.
-   **[Summarize an FSO case with case summarization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/summarize-case-using-now-assist-fso.md)**  
Generate a summary from the defined fields on the case record and quickly understand the case context by using the case summarization skill in the ServiceNow Otto for Financial Services Operations \(FSO\) application.
-   **[Close a dispute](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/closure-dispute-case.md)**  
After you have completed all tasks in a dispute case, you can add final details and close the case in the Closure playbook stage.

**Parent Topic:**[ACH disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/ach-disputes.md)

