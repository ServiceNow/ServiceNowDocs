---
title: Managing card disputes
description: Dispute management enables agents to create dispute cases for both personal and business debit and credit card accounts, and automate the process of dispute routing and fraud-related activities. Learn how agents initiate, investigate, and resolve dispute cases for personal and commercial customers.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/dispute-management/managing-card-disputes.html
release: brazil
product: Dispute Management
classification: dispute-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Dispute Management, Use, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Managing card disputes

Dispute management enables agents to create dispute cases for both personal and business debit and credit card accounts, and automate the process of dispute routing and fraud-related activities. Learn how agents initiate, investigate, and resolve dispute cases for personal and commercial customers.

By using the dispute service case and its associated tasks, you can manage dispute cases for your customers. Customers can dispute a transaction on their card account due to several reasons, such as:

-   Unauthorized transactions
-   Fraudulent activities
-   Billing errors
-   Receipt of damaged, unsatisfactory, or returned goods
-   Any other valid reasons for dispute

## Automated workflow

Dispute management incorporates predefined workflows that streamline the process. When a dispute case is initiated, a dispute request flow is automatically generated, based to the specific case requirements. This workflow is based on the following factors:

-   Information provided during the initiation stage of the case.
-   Decisions made according to predefined business rules.
-   Inputs obtained from previous tasks.

The tasks assigned to a dispute case are determined by the information or decisions updated within the case. These dispute tasks are then assigned to dedicated dispute agents, who are prompted to perform follow-up actions, such as notifying the merchant and issuing provisional or final credit.

To resolve cases, agents perform various activities such as performing investigations, and initiating chargebacks for the tasks assigned to them. Both the case and its tasks are assigned to the assignment groups or agents by using assignment rules.

For more information, see [Overview of the Dispute Management workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management-workflows.md).

## Financial adjustments

Financial adjustments are changes made to an account during a dispute, such as issuing a temporary \(provisional\) credit, reversing it, or applying a final credit based on the outcome.

In Financial Services Operations, the Financial adjustments depend on the policies, Immediate Provisional Credit, Immediate Final Credit, and No credit.

## Regulatory SLAs

In addition to regular SLAs in the dispute management workflow, the Dispute Content Pack for US Regulations is available to enable issuers in the United States to track Service Level Agreement \(SLA\) due dates that align with regulatory guidelines.

For more information, see [Exploring the Dispute Content Pack for US Regulations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-dispute-content-pack-for-us-regulation.md).

## Card data security

Where card data security is a concern, [Card Data Security](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-card-data-security.md) tokenizes primary account numbers \(PANs\) and PAN-related documents associated with a dispute case, so that Dispute Management does not store or transmit an untokenized PAN. Card Data Security only applies to card disputes.

## Dashboards

ServiceNow® Performance Analytics give service owners insight into how the team and business are performing. A dashboard with customizable views is available for Card Operations Dispute Management. For more information, see [Dispute Management dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/card-operations-dashboard.md).

-   **[Visa disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/visa-disputes.md)**  
Visa card dispute management connects agents directly to Visa Resolve Online \(VROL\), enabling chargebacks and pre-arbitration and arbitration through Visa APIs.
-   **[Mastercard disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/mastercard-disputes.md)**  
Process Mastercard card disputes with a direct connection to Mastercom, so agents can file chargebacks and work second presentments, pre-arbitration, and arbitration through Mastercard APIs.
-   **[Card disputes without network integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/work-dispute-case.md)**  
Work on a dispute case to review case information, ensure that any outstanding tasks are completed, and resolve the service request.

**Parent Topic:**[Process card and non-card disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/dispute-management.md)

