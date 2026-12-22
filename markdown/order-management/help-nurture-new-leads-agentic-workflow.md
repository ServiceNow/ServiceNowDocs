---
title: Nurturing leads using agentic workflow
description: The Help nurture new leads agentic workflow uses a team of AI agents to manage the life cycle of leads, either independently or under supervision.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/help-nurture-new-leads-agentic-workflow.html
release: brazil
topic_type: concept
last_updated: "2026-12-08"
reading_time_minutes: 1
breadcrumb: [Lead Management, Sales automation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Nurturing leads using agentic workflow

The Help nurture new leads agentic workflow uses a team of AI agents to manage the life cycle of leads, either independently or under supervision.

The Help nurture new leads agentic workflow works with a team of AI agents to assist you with managing the life cycle of leads. You can use the agentic workflow to do the following:

-   Proactively engage with initial leads
-   Book an appointment or demo to get the lead closer to qualification
-   Identify opt-outs and disinterest for lead disqualification

To modify the Help nurture new leads agentic workflow, [duplicate it](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/clone-aia-usecase.md) and adjust the settings according to your requirements. You can activate the agentic workflow template by making triggers active and setting the display settings to include the ServiceNow Otto panel.

**Note:** When you modify an agentic workflow, AI agent, or tool, update all instructions accordingly.

## AI agents

The following table lists the Help nurture new leads AI agents.

**Note:** In the Define availability screen for the AI agent, make sure that the **Status** field is enabled to activate the AI agent.

|AI agent|Role|
|--------|----|
|Lead outreach AI agent|Initiates the outreach and follow-up flow. This flow supports sales agents by sending the initial outreach and follow-up emails.|
|Lead disinterest AI agent|Handles disqualification of the lead and opt-out requests.|
|Inbound email AI agent|Initiates the inbound response handler flow. This flow supports sales agents by retrieving and analyzing the latest email records. Based on its analysis, it recommends necessary actions required to move forward with the lead.|
|Appointment management AI agent|Assists in managing appointments for lead records. The agent can create, update, or cancel appointments based on the availability of the lead owner.|

## Roles

The following table lists the roles required to activate and access the agentic workflow.

<table id="table_cnc_nyr_dfc"><thead><tr><th>

Role

</th><th>

Responsibilities

</th></tr></thead><tbody><tr><td>

Sales AI admin

</td><td>

-   Configure the agentic workflow.
-   Change AI settings.
-   Create and manage workflows and AI agents.

</td></tr><tr><td>

Sales AI user

</td><td>

Interact with AI using the ServiceNow Otto panel.

</td></tr></tbody>
</table>