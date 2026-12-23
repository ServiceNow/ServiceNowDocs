---
title: ServiceNow Otto for Vault release notes
description: Version history for the ServiceNow Otto for Vault application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-plat-sec-rn-now-assist-vault.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 4
breadcrumb: [ServiceNow Store - ServiceNow AI Platform Security version history release notes, ServiceNow Store version history release notes]
---

# ServiceNow Otto for Vault release notes

Version history for the ServiceNow Otto for Vault application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 3.1.4 - December 2026**
    -   Changed:
        -   Now Assist AI assets for Vault Console and Data Privacy are now turned off by default. Admins must turn them on before users can access them. \(PRB2140985, PRB2140986\)
        -   In the Protect application sensitive data workflow, you now select a business unit from a list in the ServiceNow Otto panel. Previously, the workflow started from a predefined set of tables for each business unit. \(PRB2142381, PRB2095105\)
    -   Fixed:
        -   In the Field encryption and auto generate access policies agentic workflow, a tool call that timed out after 1 minute left the workflow waiting indefinitely. The workflow no longer stops responding when a timeout occurs. \(PRB2111236\)
        -   The Field Encryption with Vault Module agentic workflow didn't run. It now runs as expected. \(PRB2101756\)
        -   The Access Observer workflow couldn't generate configurations when the number of active configurations reached the limit set by the com.glide.data\_observer\_allowed\_number\_access\_observer\_configuration property. Configurations are now generated correctly. \(PRB2120132\)
        -   In the Access Observer workflow, creating a configuration for the sys\_audit table showed a "table not existing" message. It now explains that the table isn't available for configuration. \(PRB2110277\)
        -   In the Access Observer workflow, entering a table name that doesn't exist showed existing configurations. You're now asked to enter a valid table name. \(PRB2110275\)
        -   In the Access Observer workflow, the calendar picker treated the selected end date as a past time. End dates are now accepted correctly. \(PRB2110274\)
        -   In the Generate Custom Data Pattern workflow, links opened in different interfaces, some in Service Portal and others in the classic UI. All links now open in the same interface. \(PRB2111294\)
        -   Data privacy prompts outside the scope of the Protect application sensitive data skill were sometimes routed to that skill. These prompts are now routed correctly. \(PRB2120103\)
        -   Security fixes
-   **Version 3.1.2 - October 2026**
    -   New
        -   Conversational anonymization policy creation. Create a new anonymization policy through the agent — set the policy details and data class, assign an anonymization technique per column, and, for user-specific policies, choose the user reference column. The validated policy is saved and ready for scheduling
        -   Conversational anonymization job creation and scheduling. Using a new or previously published policy, configure a run-once, weekly, or monthly job through the agent, add optional record-level conditions, confirm the schedule, and monitor execution status from the job schedule summary
        -   Real-time anonymization policy creation through the agent. The agent confirms that real-time anonymization is supported, then lets you select target tables and active data patterns, name the policy, and choose the target and child columns. Once created, the policy anonymizes sensitive data as records are created or updated
        -   Field encryption and auto-generate access policies agentic workflow. Request encryption for a table field, review the roles that currently have access to it, and confirm the final list. The workflow creates a module access policy for each confirmed role and then encrypts the field, so you no longer review access control lists or Access Observer logs to build the role list yourself
        -   Data Privacy setup agent. Configure channel-based data privacy through the agent, including policy creation, data pattern selection, and anonymization technique, so that sensitive data is masked before it is sent to the LLM
    -   Changed
        -   The security\_admin role is no longer used as the role masking agent for the Access Observer and Field Encryption agentic workflows. Following least-privilege principles, these workflows run without elevating to security\_admin
        -   Now Assist for Vault is now ServiceNow Otto for Vault. The application name and its references in the product have changed; functionality is unaffected
-   **Version 2.2.2 - August 2026**
    -   Changed:
        -   Starting with Australia Patch 5, Now Assist for Vault is now ServiceNow Otto for Vault. This name change reflects the evolution of AI assistance on the platform into a conversational, agentic AI experience. All existing functionality, configurations, and AI-powered security capabilities are unchanged.
        -   Azure OpenAI is now the default model for all AI assets in ServiceNow Otto for Vault, including the Discovery data pattern grouping skill and the Data Discovery Job Summarization skill. Existing configurations that use the Now LLM Service continue to work as before, and you can still select the Now LLM Service manually.
-   **Version 2.1.1 - June 2026**
    -   Use Now Assist to Vault to enhance your security posture autonomously by identifying, classifying, and protecting sensitive data in your custom applications.
    -   Surface sensitive data access by users automatically by leveraging Now Assist to configure, audit, and summarize your Access Observer logs.
-   **Version 2.0.0 - April 2026**
    -   New:
        -   Use Now Assist to Vault to enhance your security posture autonomously by identifying, classifying, and protecting sensitive data in your custom applications.
        -   Surface sensitive data access by users automatically by leveraging Now Assist to configure, audit, and summarize your Access Observer logs.
-   **Version 1.0.4 - March 2026**

    Changed: Internal fixes for performance and efficiency.

-   **Version 1.0.3 - December 2025**

    Changed: The generate custom data pattern skill uses the Now LLM Service as the default provider. You can switch to another provider as needed.

-   **Version 1.0.1 - October 2025**

    Now Assist for Vault can make it easier for admin to run common tasks like schedule data discovery job, create custom regex data patterns and also understand who has access to decryption key without going to multiple UI's.

-   **Version 1.0.0 - September 2025**

    Now Assist for ServiceNow Vault helps boost productivity by automating and simplifying routine security tasks, enabling security teams to focus on higher-value activities while ensuring consistent enforcement of data protection policies and accelerating incident response.


