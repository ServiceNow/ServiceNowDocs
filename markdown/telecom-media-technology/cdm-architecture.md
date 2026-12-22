---
title: Customer Dispute Management architecture
description: Customer Dispute Management integrates the complaint caseflow and playbook engine with telecom core and product inventory data to manage disputes end to end.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/telecom-media-technology/cdm-architecture.html
release: brazil
topic_type: concept
last_updated: "2026-11-05"
reading_time_minutes: 2
keywords: [customer dispute management, architecture, dispute state model]
breadcrumb: [Explore, Customer Dispute Management, Telecommunications, Media, and Technology \(TMT\)]
---

# Customer Dispute Management architecture

Customer Dispute Management integrates the complaint caseflow and playbook engine with telecom core and product inventory data to manage disputes end to end.

## How it works

A dispute reaches CDM through one of three intake channels: email, an existing case, or a service problem case. The playbook then drives the record through its stages. A customer dispute moves through four stages:

-   **Intake**: The dispute is registered with details of the submitter, affected product or service, and supporting documents. The customer or authorized representative receives an email notification confirming registration.
-   **Investigation**: The agent reviews the customer's previously reported records, links relevant records to the dispute, and documents key findings.
-   **Resolution and dispute analysis**: The agent drafts a resolution plan, creates resolution tasks, and records a dispute analysis including product, category, subcategory, and dispute reason.
-   **Closure**: The application proposes the resolution to the customer by email and records whether the customer accepts or rejects it. If the customer rejects the resolution, the agent generates and sends a deadlock letter. The agent notifies the customer of the outcome, records customer feedback, and closes the dispute with a resolution code and closing notes. For disputes submitted by a regulatory body, the agent sends a summary of findings, proposed resolution, and customer feedback.

For more information on the steps at each stage, see [CDM playbook stages and activities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-media-technology/cdm-playbook-stages-and-activities.md).

CDM case records use the Case Playbook for Complaints feature to capture details and execute the workflow. For more information about the Case Playbook for Complaints, see [Case Playbook for Complaints](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/csm-playbook-complaint-overview.md).

For information about using CDM cases, see [Using Customer Dispute Management case](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-media-technology/use-alternative-dispute-resolution-case.md).

## Dispute analysis

A dispute analysis record captures the analysis of a dispute using a hierarchy of product, category, subcategory, and reason. The record also identifies the assignment group responsible for the affected product line. Agents can create dispute analysis records manually during the resolution and dispute analysis stage.

## Dispute states

A dispute moves through the following states:

|State|Meaning|
|-----|-------|
|New|The dispute is registered but not yet picked up.|
|Open|The dispute is accepted for handling.|
|In Progress|The dispute is being investigated or resolved.|
|Resolved Accepted|The customer accepted the proposed resolution.|
|Resolved Denied|The proposed resolution was denied.|
|Resolved Rejected - deadlock letter generated|The customer rejected the resolution and a deadlock letter was issued.|
|Closed|The dispute is closed and the closing information is recorded.|

**Related topics**  


[Customer Dispute Management data model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-media-technology/cdm-data-model.md)

[Customer service case types](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/customer-service-case-types.md)

