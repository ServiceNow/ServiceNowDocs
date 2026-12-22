---
title: Visa disputes
description: Visa card dispute management connects agents directly to Visa Resolve Online \(VROL\), enabling chargebacks and pre-arbitration and arbitration through Visa APIs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/dispute-management/visa-disputes.html
release: brazil
product: Dispute Management
classification: dispute-management
topic_type: concept
last_updated: "2026-11-05"
reading_time_minutes: 2
keywords: [Visa disputes, Visa chargeback, Visa Resolve Online, VROL]
breadcrumb: [Card disputes, Dispute Management, Use, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Visa disputes

Visa card dispute management connects agents directly to Visa Resolve Online \(VROL\), enabling chargebacks and pre-arbitration and arbitration through Visa APIs.

Financial Services Operations Integration with Visa connects dispute workflows to Visa Resolve Online \(VROL\) through Visa Spoke. The Dispute Rules Content Pack for Visa maps intake questionnaire responses to Visa reason codes and checks chargeback eligibility against Visa Core Rules and Visa Product and Service Rules. Friendly fraud resolution is available only for Visa disputes.

A Visa dispute is handled at two levels:

-   [Visa case processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/visa-case-processing.md) covers creating the dispute case, reviewing intake, and closing the case.
-   [Visa transaction processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/work-on-a-dispute-case-integrated-with-visa.md) covers investigating each disputed transaction and working it through chargeback, pre-arbitration, and arbitration with Visa.

If you process Visa disputes without installing the Visa integration, see [Card disputes without network integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/work-dispute-case.md).

-   **[Visa case processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/visa-case-processing.md)**  
A Visa dispute case holds one or more disputed transactions and moves through intake, review, and closure. Understanding the case processing steps helps dispute agents and cardholders track progress from submission to resolution.
-   **[Visa transaction processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/work-on-a-dispute-case-integrated-with-visa.md)**  
The Dispute management workflow integrates with subflows that communicate with Visa, supporting an end-to-end dispute lifecycle from raising an initial dispute to final resolution. These subflows can help you meet Visa's chargeback deadlines and ensure successful dispute resolution.
-   **[Visa batch queue processing and scheduling](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/visa-batch-queue-processing-and-scheduling.md)**  
Financial Services Operations Integration with Visa subflows use VROL RTSI batch queue APIs to process incoming dispute data on a scheduled basis. Unlike real-time subflows that execute in response to user actions, batch queue processing runs on a predefined schedule to poll VROL for new incoming items across the dispute lifecycle.

**Parent Topic:**[Managing card disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/managing-card-disputes.md)

