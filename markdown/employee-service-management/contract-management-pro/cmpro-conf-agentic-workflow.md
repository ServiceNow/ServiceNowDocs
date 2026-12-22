---
title: Configuring agentic workflows in ServiceNow Otto for Contract Management Pro
description: Configure agentic workflows in ServiceNow Otto for Contract Management Pro so that contract fulfillers can manage and update contract repository.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/contract-management-pro/cmpro-conf-agentic-workflow.html
release: australia
product: Contract Management Pro
classification: contract-management-pro
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 5
keywords: [Enable agentic workflows in ServiceNow Otto for Contract Management]
breadcrumb: [Configure AI capabilities, Configure, Contract Management Pro, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Configuring agentic workflows in ServiceNow Otto for Contract Management Pro

Configure agentic workflows in ServiceNow Otto for Contract Management Pro so that contract fulfillers can manage and update contract repository.

The Manage contract repository agentic workflow uses the Contract Repository AI agent and the following skills to extract and process contract data autonomously:

-   **Contract Metadata extraction** — extracts key metadata fields from signed contract documents.
-   **Contract Obligation extraction** — identifies and extracts contractual obligations from signed contract documents.

Complete the following steps to activate and configure the Manage contract repository agentic workflow.

-   **[Activate Manage contract repository agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-act-repo-wf.md)**

    Activate the agentic workflow, the Contract Repository AI agent, and the Contract Metadata extraction, Duration to Days converter, and Contract Obligation extraction skills.

-   **[Configuring contract metadata extraction](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-conf-metadata-extraction.md)**

    Configure system properties and use cases for the Contract Metadata extraction skill.

-   **[Configuring contract obligation extraction](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-conf-obligation-extraction.md)**

    Configure and map use cases for the Contract Obligation extraction skill.

-   **[Activate business rules for the Manage contract repository agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/conf-repository-agentic-ai.md)**

    Activate business rules for the agentic workflow to run the AI agent autonomously.

-   **[Configuring user access and data permissions for agentic workflows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-conf-users-agentic-wf.md)**

    Configure security controls to specify the users who can discover or use the agentic workflow.

-   **[Configuring user access and data permissions for AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-conf-users-ai-agents.md)**

    Configure security controls to specify the users who can discover or use the AI agents.

-   **[Set the default notice period for the Manage contract repository agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/conf-sys-prop-default-np.md)**

    Configure system properties to set the default notice period for contract renewal and termination.

-   **[Update the contracts AI agents handler script include](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-script-includ-agenticAI.md)**

    Update the script include if you have customized the agentic workflow to run it autonomously.

-   **[Enable notifications for AI extracted metadata and obligations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-na-me-agentic-ntf.md)**

    Enable email notifications to alert users when metadata extraction is complete.


By default, all agentic workflows and AI agent records are read only. To modify an agentic workflow, duplicate it and then update it. For more information, see [Duplicate an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/clone-aia-usecase.md), [Create an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/configure-use-case-ai-agents.md), and [Modify an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/modify-aia-use-case.md).

-   **[Activate Manage contract repository agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-act-repo-wf.md)**  
Activate the Manage contract repository agentic workflow, its AI agent, and associated skills to enable AI to extract metadata and obligations from signed contracts and calculate contract reminder dates.
-   **[Configuring contract metadata extraction](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-conf-metadata-extraction.md)**  
Configure system properties and use cases for metadata extraction so that a contract manager can use AI to extract metadata from a contract and add the extracted information to the contract repository.
-   **[Configuring contract obligation extraction](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-conf-obligation-extraction.md)**  
Configure and map use cases for the contract obligation extraction skill in the AI Admin Hub console to automatically extract key contractual obligations from signed contracts.
-   **[Activate business rules for the Manage contract repository agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/conf-repository-agentic-ai.md)**  
Activate the Agentic AI - Set reminders for contract and the Agentic AI Set reminders for Econtract business rules to autonomously run the Manage contract repository agentic workflow.
-   **[Configuring user access and data permissions for agentic workflows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-conf-users-agentic-wf.md)**  
Configure the security controls to specify the users who can discover or use the agentic workflow, and provide data permissions for the agentic workflow.
-   **[Configuring user access and data permissions for AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-conf-users-ai-agents.md)**  
Configure the security controls to specify the users who can discover or use the agentic workflow, and provide data permissions for AI agents.
-   **[Set the default notice period for the Manage contract repository agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/conf-sys-prop-default-np.md)**  
Configure system properties to set the default notice period for the Manage contract repository agentic workflow.
-   **[Update the contracts AI agents handler script include](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-script-includ-agenticAI.md)**  
Update the ContractsAIAgentsHelper script include to add the sys\_id of a customized Manage contract repository agentic workflow to run the agentic workflow autonomously.
-   **[Enable notifications for AI extracted metadata and obligations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-na-me-agentic-ntf.md)**  
Enable the email notifications for metadata extraction and obligation extraction to notify users when metadata extraction and obligation extraction are complete.
-   **[Post-upgrade steps for ServiceNow Otto for Contract Management Pro](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-na-upgrade-steps.md)**  
If you are upgrading to ServiceNow Otto for Contract Management Pro from Yokohama \(Patch 2 and lower\) or Xanadu \(Patch 8 and lower\), and you have customized use cases, run a fix script to migrate the existing data to the AI Admin Hub console.

**Parent Topic:**[Configure AI capabilities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/confg-na-in-cmpro.md)

**Related topics**  


[Install the Contract Management Pro - Prime plugin]()

[Configure data permissions for AI skills]()

[Select large language models for use cases in ServiceNow Otto for Contract Management Pro]()

[Configuring contract analysis]()

