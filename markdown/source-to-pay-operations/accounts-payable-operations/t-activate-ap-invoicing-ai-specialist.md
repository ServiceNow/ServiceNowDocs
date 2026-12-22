---
title: Activate the Accounts Payable Invoicing AI Specialist
description: Activate the Accounts Payable Invoicing AI Specialist, its AI agents, and its AI skills so that it can process supplier invoice cases in the LUX Workspace for Accounts Payable Operations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/t-activate-ap-invoicing-ai-specialist.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 4
keywords: [AP Invoicing AI specialist, activate AI agents, activate AI skills, AI Invoice worker, AI Agent Studio, AI Admin Hub]
breadcrumb: [Configure, LUX Workspace for Accounts Payable Operations, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Activate the Accounts Payable Invoicing AI Specialist

Activate the Accounts Payable Invoicing AI Specialist, its AI agents, and its AI skills so that it can process supplier invoice cases in the LUX Workspace for Accounts Payable Operations.

## Before you begin

Role required: admin

## About this task

The Accounts Payable Invoicing AI Specialist, its AI agents, and its AI skills are inactive by default. To process invoice cases, activate them in this order:

1.  The Accounts Payable Invoicing AI Specialist
2.  The AI agents: AI Invoice worker, Invoice Document Triage, Invoice Extraction and Staging Agent, and Invoice Normalization Agent
3.  The AI skills: ERP Error Interpreter skill, Relevant invoice finder, Rejection Handler, and Duplicate invoice detection

For more information about what each agent does, see [AI agents for invoice processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/c-ai-agentic-invoice-processing.md).

**Note:** The specialist and agent records belong to the Accounts Payable AI Specialist application. When the current application is Global, their pages show a read-only message. You can still activate the agents without changing the current application.

## Procedure

1.  Activate the Accounts Payable Invoicing AI Specialist.

    1.  Navigate to **All** &gt; **AI Agent Studio**.

    2.  Select **Agentic solutions**, and then select the **AI specialists** tab.

    3.  Select **AP Invoicing AI specialist**.

        **Important:** Select the name of the AI specialist, not the icons on its card. One of the icons deletes the AI specialist and its copies, and you can't undo the deletion.

        The map shows the Accounts Payable Invoicing AI Specialist, the AI Invoice worker agent, and the three agents that the AI Invoice worker agent calls.

        \[Omitted image "apo-lux-specialist-map.png"\] Alt text: Map of the AP Invoicing AI specialist showing the AI Invoice worker agent and the three agents it calls, each with a View link.

    4.  On the **AP Invoicing AI specialist** card, select **View**, and then select **Management**.

    5.  Turn on **Publish this AI specialist** and **Activation**, and then select **Save**.

    6.  On the **Who manages this base specialist?** drop-down, select a manager.

        The other settings in the **Management** section are preconfigured. The **Where it's managed** field is set to Source-to-Pay Workspace.

        \[Omitted image "apo-lux-specialist-activation.png"\] Alt text: The Management section of the AP Invoicing AI Specialist page with the Publish this AI specialist and Activation toggles turned on. The header shows the status Active.

2.  Activate the AI agents.

    1.  Select the map tab, and then on the **AI Invoice worker** card, select **View**.

        The agent page opens. The settings in each section of the page are preconfigured, so you don't need to change any of them before you activate the agent. When the current application is Global, you can't edit these settings.

<table id="table-apo-lux-agent-page-sections"><thead><tr><th>

Section

</th><th>

Preconfigured settings

</th></tr></thead><tbody><tr><td>

Definitions

</td><td>

The **Name**, **Description for LLM discovery**, **Modality**, **How-to instructions**, and **AI agent's expertise** fields define what the agent does. The modality is **Chat**.

 The **How-to instructions** field shows a message that the instructions exceed the 8000-character limit. The message doesn't stop you from activating the agent.

</td></tr><tr><td>

Tools

</td><td>

The script tools that the agent uses:

 -   AI Invoice worker: 10 tools, such as Invoice Document Split and Process Split documents, Execute Determinations, and Trigger erp processing
-   Invoice Document Triage: 2 tools
-   Invoice Extraction and Staging Agent: 2 tools
-   Invoice Normalization Agent: 3 tools


</td></tr><tr><td>

Access rules

</td><td>

-   **Allowed users**: **Users with specific roles**, with the sn\_ap\_apm.accounts\_payable\_specialist role
-   **Allow third-party AI agents that meet access requirements to access this AI agent**: turned on for the AI Invoice worker agent and turned off for the other agents
-   **Identity type**: **AI user**, with the AP Invoicing AI Specialist AI user


</td></tr><tr><td>

Test scenarios

</td><td>

No test scenarios are added. You don't need to add or run a test scenario to activate the agent.

</td></tr><tr><td>

Triggers

</td><td>

No triggers are added.

</td></tr><tr><td>

Channels

</td><td>

The **Otto panel** and **Otto chat assistants** settings are turned off.

</td></tr><tr><td>

Model providers

</td><td>

No unsupported model providers are selected. Only users with the maint role can change this setting.

</td></tr><tr><td>

Memories

</td><td>

The **Identify categories** and **Allow this AI agent to learn from past executions** settings are turned off.

</td></tr></tbody>
</table>    2.  Select **Activate**.

        \[Omitted image "apo-lux-agent-activate.png"\] Alt text: AI Invoice worker agent page showing inactive status with Activate button

    3.  Repeat the previous two substeps for each of the other agents.

        -   Invoice Document Triage
        -   Invoice Extraction and Staging Agent
        -   Invoice Normalization Agent
3.  Turn on the AI skills.

    1.  Navigate to **All** &gt; **AI Admin Hub**.

    2.  Select the **AI Skills** tab, and then select **Finance &amp; Supply Chain** &gt; **Common Finance &amp; Supply Chain features**.

    3.  On the **ERP Error Interpreter skill** card, select **Turn on**.

        The dialog shows the roles in the access control list \(ACL\) of the skill. The ACL is preconfigured, so you don't need to change it.

        \[Omitted image "apo-lux-skill-turn-on.png"\] Alt text: The Turn on Duplicate invoice detection dialog.

    4.  Select **Turn on**, and then select **Back to skills**.

    5.  Select **Accounts Payable Operations**, and then repeat the previous two substeps for each of the following skills:

        -   Relevant invoice finder
        -   Rejection Handler
        -   Duplicate invoice detection
        If a skill isn't on the first page, search for it or go to the next page.


## Result

The Accounts Payable Invoicing AI Specialist, its four agents, and its four AI skills are active, and the Accounts Payable Invoicing AI Specialist can process invoice cases.

-   On the specialist page and on each agent page, the status is Active. On each agent page, the **Activate** button changes to **Deactivate**.
-   In AI Admin Hub, each skill card shows the status Active.

\[Omitted image "apo-lux-agent-active.png"\] Alt text: The AI Invoice worker agent page with the status Active and the Deactivate button in the header.

