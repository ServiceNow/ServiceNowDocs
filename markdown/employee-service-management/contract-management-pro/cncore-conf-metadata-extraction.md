---
title: Configuring contract metadata extraction
description: Configure system properties and use cases for metadata extraction so that a contract manager can use AI to extract metadata from a contract and add the extracted information to the contract repository.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/contract-management-pro/cncore-conf-metadata-extraction.html
release: australia
product: Contract Management Pro
classification: contract-management-pro
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 3
keywords: [Use cases for contract metadata extraction, Now Assist use cases, Contract metadata extraction, Now Assist in contract management pro, ServiceNow Otto for contract management pro, AI for contract management pro]
breadcrumb: [Configure agentic workflows, Configure AI capabilities, Configure, Contract Management Pro, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Configuring contract metadata extraction

Configure system properties and use cases for metadata extraction so that a contract manager can use AI to extract metadata from a contract and add the extracted information to the contract repository.

**Important:** Beginning with the December 2026 release, generative AI skills, AI agents, agentic workflows, and AI specialists are turned OFF by default.

The Contract Metadata extraction skill is part of the Manage contract repository agentic workflow, along with the Duration to Days converter and Contract Obligation extraction skills. Before configuring, activate the workflow and its skills. For more information, see [Activate Manage contract repository agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-act-repo-wf.md).

Complete the following steps to configure contract metadata extraction.

-   **[Create use cases for contract metadata extraction](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-na-usecase-me.md)**

    Create a use case to define the information that you want AI to detect in a contract document.

-   **[Map a use case for contract metadata extraction](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-na-usecase-mappings-me.md)**

    Map a use case to specific tables and define conditions to apply the use case for metadata extraction.

-   **[Configure system properties for contract metadata extraction](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-conf-sys-prop-na.md)**

    Configure system properties to specify whether metadata extraction is initiated automatically or manually.

-   **[Enable notification for contract metadata extraction](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-config-notf-na-metadata.md)**

    Enable email notifications so that users are notified when metadata extraction is complete.

-   **[Configure the URL for metadata extraction notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-config-ext-wrkspc-email.md)**

    Configure an extension point to update the workspace URL in email notifications so that users can navigate to the correct workspace.

-   **[Configure an extension point to add contract metadata](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/config-ext-pt-to-add-metadata.md)**

    Update the script in an extension point to specify fields where extracted information is added for unmapped fields of a metadata extraction use case.


-   **[Create use cases for contract metadata extraction](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-na-usecase-me.md)**  
Create a use case for contract metadata extraction to define the information that you want AI to detect in a document.
-   **[Map a use case for contract metadata extraction](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-na-usecase-mappings-me.md)**  
Map a use case to specific tables, and define conditions to apply the use case for metadata extraction.
-   **[Configure system properties for contract metadata extraction](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-conf-sys-prop-na.md)**  
Configure system properties to specify whether the contract metadata extraction should be automatically initiated or manually.
-   **[Enable notification for contract metadata extraction](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-config-notf-na-metadata.md)**  
Enable the notification for contract metadata extraction to receive email notifications when metadata extraction is completed.
-   **[Configure the URL for metadata extraction notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-config-ext-wrkspc-email.md)**  
Configure an extension point to update the workspace URL in email notifications, so that users can navigate to the correct workspace and view the extracted metadata.
-   **[Configure an extension point to add contract metadata](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/config-ext-pt-to-add-metadata.md)**  
Update the script in an extension point to specify fields in a related contract repository table where you want to add the extracted information for unmapped fields of a metadata extraction use case.

**Parent Topic:**[Configuring agentic workflows in ServiceNow Otto for Contract Management Pro](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-conf-agentic-workflow.md)

