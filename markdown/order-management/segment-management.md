---
title: Segment management
description: Group entities effectively based on value, performance, or relevance using the Segment Management application \(sn\_seg\) to confirm that all customers or entities are treated equally.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/segment-management.html
release: brazil
topic_type: concept
last_updated: "2026-12-22"
reading_time_minutes: 2
breadcrumb: [Partner Relationship Management, Explore, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Segment management

Group entities effectively based on value, performance, or relevance using the Segment Management application \(sn\_seg\) to confirm that all customers or entities are treated equally.

Define segments and set specific criteria levels to limit the ability to differentiate support levels, incentives, or even visibility. Segmentation enables organizations to engage entities effectively and offer incentives based on the criteria mapped for each segment.

Create and manage various segments to enable structured customer groupings. You can assign different segment structures to different programs and define criteria to drive consistent customer progression.

## Partner programs and segments

In Partner Relationship Management, a partner program is a structured initiative that channel partners join. Examples include a Reseller program, a Managed service provider \(MSP\) program, or an Authorized Training Partner \(ATP\) program. A channel partner can belong to multiple programs but holds exactly one segment within each program.

|Element|What it does|Table|
|-------|------------|-----|
|Partner program|Defines the program, its start and end dates, and its status.|Partner Program \[sn\_prm\_partner\_program\]|
|Program segment|Maps a segment, such as a tier, to a program. One segment can be marked as the default for the program.|Program Segment Mapping \[sn\_prm\_program\_segment\_mapping\]|
|Partnership|Associates a channel partner with a program and with one of the program segments. It records the onboarded and offboarded dates.|Partner Program Relationship \[sn\_prm\_partner\_program\_relationship\]|
|Program criteria|Associates entity criteria with a partner program.|Program Criteria \[sn\_prm\_program\_criteria\]|
|Program segment criteria|Associates entity criteria with a program segment mapping.|Program Segment Criteria \[sn\_prm\_program\_segment\_criteria\]|

A partner program can be in one of the following statuses: **Draft**, **Approved**, **Rejected**, or **Retired**. A partnership can be in one of the following statuses: **Draft**, **Approved**, **Rejected**, **Suspended**, or **Retired**.

To set up partner programs, see:

-   [Create Partner Programs on CRM Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-partner-programs-on-workspace.md)
-   [Create Partnerships on the CRM Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-partnerships-on-workspace.md)
-   [Configure Partner Program table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-partner-program-table.md)
-   [Configure Partner Program Relationship table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-partner-program-relationship-table.md)
-   [Configure Program Segment Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-program-segment-mapping.md)
-   [Configure Program Segment Criteria](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-program-segment-criteria.md)
-   [Configure Program Criteria](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-program-criteria.md)

## What to explore next

To configure segment management, see [Configuring Segment Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-segment-management.md).

