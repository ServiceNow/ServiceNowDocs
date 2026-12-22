---
title: Tables installed with Grants Management
description: This section describes the tables installed with the Grants Management application and shows how they store and manage information.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-data-model-gm-tables.html
release: brazil
topic_type: reference
last_updated: "2026-03-12"
reading_time_minutes: 2
keywords: [grants management, tables, data model, government services]
breadcrumb: [Grants Management, Data Model, Reference, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Tables installed with Grants Management

This section describes the tables installed with the Grants Management application and shows how they store and manage information.

## Grants Management tables installed

|Table|Description|Extends Table|
|-----|-----------|-------------|
|Grants Management Case|Contains cases associated with grant management, including application details, review status, and decision outcomes.|Government Service Case|
|Funding Allocation Review Task|Captures the recommendation reason and automatically computes the proposal and funding/decline counts along with the total allocated amount.|Government Service Task|
|Funding Allocation Proposal Mapping|Links individual proposals to a Funding Allocation Review Task. A flag indicates whether the proposal is included in the batch or removed during the review.|None|
|Grant Award|Contains the grant awards made under a grant program, including the total awarded and disbursed amounts and the disbursement plan. Defines the roles that have read and write access to the award.|Planning Item|
|Grant Agreement|Contains the signed agreement that is linked to a grant award.|Contract|
|Disbursement Review Task|Contains the disbursements of a grant award, including the percentage of funds, the allocated amount, the approved amount, and linked milestones.|Task|
|Applicant Program Milestone|Contains the performance milestones of a grant award and is used to track the status.|Milestone|
|Program Related Party|Links users to a grant program or award and defines their access levels.|None|
|Required Documents|Maps a record to its list of required documents such as milestones, goals, or deliverables.|None|
|Government Service Case|Contains records of individual cases related to government services, tracking requests, interactions, and resolutions for constituents seeking assistance from government agencies.|Customer Service Case|
|Government Service Task|Contains tasks associated with government service cases, outlining specific actions to be performed, their status, and assigned personnel.|Customer Service Task|
|Constituent Profile|Contains detailed profiles of constituents, including personal information, contact details, and engagement history with government services.|Consumer Profile|
|Business Profile|Contains profiles of businesses interacting with government agencies, documenting registration information, contact details, and service engagements.|None|
|Business Registration Request|Contains information about new business registration requests.|None|
|Government Service Document|Contains information about service-related documents required for government service requests and case management.|Documents|
|Government Service Evaluation Task|Contains information about evaluation tasks for assessing the quality and outcomes of government services provided to constituents.|Government Service Task|

**Parent Topic:**[Public Sector Digital Services Grants Management Data Model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-data-model-gm.md)

