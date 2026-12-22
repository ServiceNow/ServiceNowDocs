---
title: L1 APO Service Desk Specialist
description: The L1 APO Service Desk Specialist is a worker agent that processes incoming invoice inquiries using knowledge articles and historical data. The AP agents to focus on more complex work.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/l1-apo-service-desk-specialist.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 3
keywords: [L1 APO Service Desk Specialist, autonomous worker, invoice inquiries, agentic AI, pre-built skills]
breadcrumb: [AI L1 APO Service Desk Specialist, Email parser agent for APO, Use ServiceNow Otto for Accounts Payable Operations \(APO\), ServiceNow Otto for APO, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# L1 APO Service Desk Specialist

The L1 APO Service Desk Specialist is a worker agent that processes incoming invoice inquiries using knowledge articles and historical data. The AP agents to focus on more complex work.

The Zero Touch Service Desk \(ZTSD\) for APO enables AI L1 Service Desk automation for inquiry cases through a flexible, agentic AI architecture.

## Capabilities

The L1 APO Service Desk Specialist uses pre-built skills and AI agents to:

-   Classify and triage incoming invoice inquiry cases
-   Investigate invoice details and related records
-   Generate and deliver resolutions autonomously
-   Communicate updates to suppliers and employees
-   Escalate cases to human agents when AI confidence is low

## How it works

A requester submits inquiry case through channels such as web, email, virtual agent, mobile, and manual entry. Invoice case is automatically assigned to AI L1 APO Service Desk Specialist through assignment rules. The worker agent searches knowledge base articles, historical data and the confidence score \(&gt;70 threshold\) to generate resolutions and close the case automatically or escalate to AP specialist for further analysis. When ZTSD is inactive or paused, the worker agent can resume processing the AP case anytime and provide case resolution without human intervention.

The following steps describe how the L1 APO Service Desk AI Specialist processes invoice inquiry.

1.  A user submits invoice inquiry through supplier portal.
2.  The system checks whether the L1 APO Service Desk AI Specialist is active.

    **Note:** If the agent is not active, the request proceeds with the standard triage process and the following steps do not apply.

3.  The request is assigned to the L1 APO Service Desk AI Specialist.
4.  The L1 APO Service Desk AI Specialist agent triggers and searches knowledge base articles and previously resolved invoice inquiry case requests for a resolution.
5.  The agent provides a resolution with helpful reference links in the **Resolution Notes** section. This gives the requester quick access to supporting documentation.
6.  The agent routes the case based on confidence scoring:
    -   Score above 70%: The case state changes to **Awaiting Acceptance**. The resolution is sent to the requester for acceptance and the case switches to read-only mode.
    -   Score at or below 70%: The case state changes to **Draft**. The agent assigns the case to the Procurement Service Management assignment group for fulfiller review.
7.  The requester receives the resolution by email and can access it in **My Tasks** in Employee Center or in the **To-Do** tab of the inquiry case details page.


## Case resolution outcomes

-   Accepted by requester: The case closes and is marked as **Closed Completed**.
-   Rejected with Advanced Work Assignment active: The case state changes to **Work in Progress** and escalates to a fulfiller for human follow-up. For more information on Advanced Work Assignment, see [Advanced Work Assignment in Accounts Payable Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/advanced-work-assignment.md).
-   Rejected with Advanced Work Assignment inactive: The agent is unassigned from the case.
-   No response within 72 hours: A scheduled job closes the case as **Closed Completed**.

## Key components

The following table describes the key components of the L1 APO Service Desk Specialist.

## Plugins

To access the AI L1 APO Service Desk Specialist, the following plugins must be installed:

-   ServiceNow Otto for Accounts Payable Operations \(APO\)
-   Zero Touch Service Desk plugin \(`snc.sn_ztsd`\)

## Knowledge sources

The L1 APO uses AI search profile to search the knowledge base articles, previously published articles, historical data for effective case resolution.

