---
title: Configure AI capabilities
description: As an AI administrator, configure ServiceNow Otto for Contract Management Pro so that contract fulfillers can use the AI capabilities while working on contract documents or search the contracts for information from the ServiceNow Otto panel.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/contract-management-pro/confg-na-in-cmpro.html
release: australia
product: Contract Management Pro
classification: contract-management-pro
topic_type: concept
last_updated: "2026-12-10"
reading_time_minutes: 4
keywords: [activate now assist in contract management, activate now assist in contract management pro, now assist in contract management pro, now assist for contract management pro, Now Assist in contract management pro, ServiceNow Otto for contract management pro, AI for contract management pro, AI in contract management pro]
breadcrumb: [Configure, Contract Management Pro, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Configure AI capabilities

As an AI administrator, configure ServiceNow Otto for Contract Management Pro so that contract fulfillers can use the AI capabilities while working on contract documents or search the contracts for information from the ServiceNow Otto panel.

**Important:** Beginning with the December 2026 release, generative AI skills, AI agents, agentic workflows, and AI specialists are turned OFF by default.

To use the AI capabilities in ServiceNow Otto for Contract Management Pro, install the Contract Management Pro - Prime plugin, then activate and configure the skills, agents, and agentic workflows listed in the following table. For installation instructions, see [Install the Contract Management Pro - Prime plugin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-install-prime.md)x.

<table id="table_cmpro_ai_capabilities"><thead><tr><th>

Capability

</th><th>

AI assets

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Manage contract repository agentic workflow

</td><td>

-   Contract Repository AI agent
-   Contract Metadata extraction skill
-   Duration to Days converter skill
-   Contract Obligation extraction skill

</td><td>

Extracts metadata and obligations from signed contracts, calculates reminder dates based on contract terms, and enables users to review and approve extracted information before updating the contract repository.

</td></tr><tr><td>

Conversational contract search and insights agentic workflow

</td><td>

-   Search contracts AI agent
-   Content insights AI agent
-   Contract Information retrieval skill
-   Contracts query classifier skill
-   Contracts query enhancer skill
-   Search contract with contextual input skill
-   Contract search result visualizer skill

</td><td>

Queries contract documents using natural language and dialogue-driven queries to find relevant information, including contract metadata, document content, and summarization.

</td></tr><tr><td>

Contract Analysis skill

</td><td>

Clause Presence Evaluator skill

</td><td>

Analyzes contract documents to evaluate the presence of specific clauses and assess contract risk.

</td></tr></tbody>
</table>Complete the following steps to configure each AI capability.

-   **[Install the Contract Management Pro - Prime plugin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-install-prime.md)**

    Install the Contract Management Pro - Prime plugin \(sn\_cm\_ai\_prime\) required for all AI capabilities.

-   **[Configuring agentic workflows in ServiceNow Otto for Contract Management Pro](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-conf-agentic-workflow.md)**

    Activate and configure the Manage contract repository agentic workflow to extract metadata and obligations from signed contracts.

-   **[Configure Conversational contract search and insights](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-conf-converse-skill.md)**

    Activate and configure the Conversational contract search and insights agentic workflow to enable natural language search across contract documents.

-   **[Configuring contract analysis](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-conf-contract-analysis.md)**

    Activate and configure the Contract Analysis skill to evaluate the presence of specific clauses in contract documents.


You can use Now LLM Service, Azure OpenAI, Google Gemini or Anthropic Claude as the AI model provider for all generative AI skills and AI agents. Use the Configuration Controls in [Super Intelligence Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/aict-landing.md) to define which options are available, then set the skill-level preferences in the [AI Admin Hub console](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/manage-large-language-models.md). For more information, see [Large language models on the ServiceNow AI Platform®](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/exploring-large-language-models.md).

-   **[Install the Contract Management Pro - Prime plugin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-install-prime.md)**  
Install the Contract Management Pro - Prime plugin \(sn\_cm\_ai\_prime\) to use agentic workflows, conversational search, and contract analysis AI capabilities in ServiceNow Otto for Contract Management Pro.
-   **[Configure data permissions for AI skills](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-conf-roles-skills.md)**  
Add the user roles for the skill to specify the roles that AI uses to access data while performing a task. The user roles control the information that AI can read, update, or share, based on the permissions of the selected roles.
-   **[Select large language models for use cases in ServiceNow Otto for Contract Management Pro](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-na-manage-llm.md)**  
Select a large language model \(LLM\) provider for a contract analysis or metadata extraction use case.
-   **[Configuring contract analysis](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-conf-contract-analysis.md)**  
Configure use cases with associated field groups and fields, and map them to clauses and expected responses. AI uses the applicable use case to analyze a contract document and identify non-standard and missing clauses.
-   **[Configuring agentic workflows in ServiceNow Otto for Contract Management Pro](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-conf-agentic-workflow.md)**  
Configure agentic workflows in ServiceNow Otto for Contract Management Pro so that contract fulfillers can manage and update contract repository.

**Parent Topic:**[Configuring Contract Management Pro](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-config-cmpro.md)

