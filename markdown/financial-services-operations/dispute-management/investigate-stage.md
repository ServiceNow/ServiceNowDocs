---
title: Investigate stage
description: The Investigate stage of the card dispute includes activities such as issuing provisional credit, reviewing participating merchant alerts, and investigating the transaction.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/dispute-management/investigate-stage.html
release: brazil
product: Dispute Management
classification: dispute-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 3
keywords: [card disputes]
breadcrumb: [Visa transaction processing, Visa disputes, Card disputes, Dispute Management, Use, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Investigate stage

The **Investigate** stage of the card dispute includes activities such as issuing provisional credit, reviewing participating merchant alerts, and investigating the transaction.

The dispute agent manages disputed transactions through various tasks in the **Dispute Workspace**. The **Investigate** stage of the card dispute includes the following key tasks:

|Activity|Description|
|--------|-----------|
|[Report fraud](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/report-fraud-visa.md)|Fraud report activity, when the dispute category is **Fraud**.|
|[Issue provisional credit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/issue-provisional-credit-visa.md)|Provisional credit for transactions that qualify for IPC.|
|[Determine recovery option for providing final credit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/recovery-option-for-final-credit-visa.md)|Recovery options for transactions that qualify for immediate final credit \(IFC\).|
|[Provide immediate final credit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/provide-immediate-final-credit-visa.md)|Final credit for transactions qualifying for IFC after setting the recovery option.|
|[Review participating merchant alerts for Visa disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/alert-merchant-regarding-dispute-visa.md)|Merchant alerts and options **Declined dispute** to proceed or **Accepted dispute** to end the life cycle and move to closure.|
|[Investigate Visa transactions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/manually-investigate-disputed-transaction-visa.md)|Transaction investigation and options to pursue chargeback or end the life cycle for the transaction.|

If the chargeback eligibility rules are evaluated as ineligible and **Pursue chargeback** is set to **Yes**, the system triggers an approval request for the dispute manager. The manager reviews the approval task and can select **Approve** to proceed further or select **Reject** to return to the investigation task. When the manager approves, the dispute agent proceeds with the dispute case.

-   **[Detect friendly fraud](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/resolve-friendly-fraud.md)**  
Detect friendly fraud and determine the course of action required depending on the amount being disputed, the customer relationship, and the outcome of the detection logic. When the Friendly fraud AI agent is enabled as part of the Help resolve friendly fraud disputes agentic workflow, the agent recommends an action and helps draft the customer response.
-   **[Manage customer communication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/resolve-fraud-customer-communication.md)**  
Provide a response and feedback to the customer for a decision made on a dispute, such as friendly fraud.
-   **[Issue provisional credit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/issue-provisional-credit-visa.md)**  
Initiate temporary provisional credit to the Visa card holder.
-   **[Determine recovery option for providing final credit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/recovery-option-for-final-credit-visa.md)**  
Complete the Recovery option task to choose whether to pursue chargeback for a Visa transaction where final credit to the card customer will be provided.
-   **[Provide immediate final credit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/provide-immediate-final-credit-visa.md)**  
Issue immediate final credit to the Visa card holder.
-   **[Review participating merchant alerts for Visa disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/alert-merchant-regarding-dispute-visa.md)**  
Alert the merchant about a Visa card transaction dispute.
-   **[Investigate Visa transactions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/manually-investigate-disputed-transaction-visa.md)**  
If a merchant refuses a transaction dispute, the case may move to the manual investigation task.

**Parent Topic:**[Visa transaction processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/work-on-a-dispute-case-integrated-with-visa.md)

**Related topics**  


[Report fraud](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/report-fraud-visa.md)

[Issue provisional credit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/issue-provisional-credit-visa.md)

[Determine recovery option for providing final credit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/recovery-option-for-final-credit-visa.md)

[Provide immediate final credit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/provide-immediate-final-credit-visa.md)

[Review participating merchant alerts for Visa disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/alert-merchant-regarding-dispute-visa.md)

[Investigate Visa transactions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/manually-investigate-disputed-transaction-visa.md)

