---
title: Configuring Contract Management Pro
description: Install and configure foundational data for Contract Management Pro to effectively manage contract lifecycle for your organization.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/contract-management-pro/cncore-config-cmpro.html
release: australia
product: Contract Management Pro
classification: contract-management-pro
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 2
keywords: [Configure Contract Management Pro, Configure Word Add-in, Configure contract templates, Configure Contract Workspace, Configure Obligation Management, Create word document template, Contract configuration]
breadcrumb: [Contract Management Pro, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Configuring Contract Management Pro

Install and configure foundational data for Contract Management Pro to effectively manage contract lifecycle for your organization.

## Configuration overview

This section provides a guided overview of all foundational setup tasks, from installing the application and integrating key tools, to defining contract types, templates, and repository rules.

**Note:** For standalone requests the configurations should be done on the Contract Request table \[sn\_cm\_core\_contract\_request\].

\[Omitted image "mmasset0021414-configuring-contract-management-pro-horizontal.png"\] Alt text: Flowchart with nine steps for setting up Contract Management Pro

1.  [Install Contract Management Pro](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-install-cmpro.md)

    Install the  Contract Management Pro application. The application installs related  ServiceNow® Store applications and plugins, if they aren’t already installed.

2.  [Set up record producers for legal contracts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-service-delivery/snlc-create-legal-contract.md)

    Create a record producer and specify base system settings so users can initiate contract request to seek legal department's guidance on legal contracts.

3.  [Configure the Microsoft Word add-in for ServiceNow Contracts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-config-word-addin.md)

    Configure the Microsoft Word add-in for ServiceNow Contracts so that you can setup contract templates in Microsoft Word.

4.  [Configuring external applications for Contract Management Pro](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-set-ext-app-config.md)

    Set up external application in Contract Management Pro to support electronic signature and external storage.

5.  [Create a contract type](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-create-contract-type.md)

    Define various types of contract used in your organization and associate it with a contract model.

6.  [Contract templates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-document-templates.md)

    Create a contract template to add content controls for contract metadata, clauses, signatories, and dynamic tables. Contract documents in own-paper requests are generated from these contract templates based on contract type and other applicable rules.

7.  [Define an internal signatory rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-define-internal-signers-rule.md)

    Define an internal signatory rule to specify signatories for a contract template.

8.  [Configure contract template rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-config-template-rules.md)

    Define rules to select contract templates for generating contract documents in a contract request.

9.  [Configure contract repository](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-contract-config.md)

    Define a contract repository and map it to a specific table to store the executed contracts.

10. \(Optional\) [Configure additional features in Contract Management Pro](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-additional-feature.md)

    Set up these configurations to explore other useful capabilities in Contract Management Pro such as, enabling email notifications, related lists in contract requests, generating audit certificate, and activating contract workspace.

11. \(Optional\) [Configure contract request functionality for your workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-uptake-steps.md)

    Set up Contract Management Pro for your workspace.


