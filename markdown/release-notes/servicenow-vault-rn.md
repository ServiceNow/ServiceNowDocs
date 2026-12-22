---
title: ServiceNow Vault release notes
description: The ServiceNow Vault application provides a set of data security tools that protect sensitive information from unauthorized access, corruption, or theft throughout its entire life cycle. See the following sections for release notes by version.This release of Vault Console version 3.1.2, ServiceNow Otto for Vault version 3.1.3, and Vault Suite version 1.1.3 focuses on fixing issues that affected customers, so you get more reliable workflows, graphs, and guided setup. It also turns AI assets off by default and removes Code Signing graphs from Vault Console.Starting with Vault Suite version 1.1.2, Code Signing isn't installed as part of Vault Suite.For the October 2026 release of ServiceNow Otto for Vault version 3.1, use an agentic workflow to classify sensitive data across a large table estate without labeling each column by hand, and stay informed about data protection coverage with a monthly Vault coverage report email.ServiceNow Vault reduces the effort of monitoring and protecting sensitive data, adding AI-generated Insights, and log export monitoring to Vault Console, generating module access policies as part of field encryption, and applying Zero Trust Access default policies on install.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/servicenow-vault-rn.html
release: brazil
topic_type: topic
last_updated: "2026-07-13"
reading_time_minutes: 11
keywords: [ServiceNow Vault, Vault Console, ServiceNow Otto for Vault, Vault Suite, ServiceNow Vault, Vault Suite, code signing, ServiceNow Vault, Vault Console, ServiceNow Otto for Vault, Vault by Default, data discovery, data classification, anonymization, Workflow Data Fabric, ServiceNow Vault, Vault Console, ServiceNow Otto for Vault, Vault by Default, data classification, anonymization, Zero Trust Access, code signing, Log Export Service]
breadcrumb: [ServiceNow AI Platform security release notes, Product release notes]
---

# ServiceNow Vault release notes

The ServiceNow Vault application provides a set of data security tools that protect sensitive information from unauthorized access, corruption, or theft throughout its entire life cycle. See the following sections for release notes by version.

## About ServiceNow Vault

-   Protect sensitive data across its entire life cycle by implementing encryption, data discovery, classification, anonymization, zero trust access, and log export from a unified console.
-   Accelerate deployment by installing the Vault Suite store application, which installs all ServiceNow Vault plugins in a single step: Vault Console, Data Privacy, Field Encryption, and Zero Trust Access. You don't have to install or configure each plugin separately.
-   Automate security administration tasks using AI capabilities provided by the ServiceNow Otto for Vault application to generate custom data patterns, recommend data classifications for applications, monitor data access, and secure custom applications
-   Gain visibility into your security posture with a centralized dashboard that track metrics across all Vault tools.
-   ServiceNow Vault is a bundle of the following products:
    -   [Vault Console](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/vault-dashboard.md)
    -   [Data Discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/data-discovery-landing.md)
    -   [Data Privacy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/data-privacy-landing.md)
    -   [Zero Trust Access \(ZTA\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/session-access.md)
    -   [Field Encryption](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/field-encryption.md)
    -   [Cloud Encryption](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/dare-overview.md)
    -   [Log Export Service \(LES\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-intro.md)

See [ServiceNow Vault](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/servicenow-vault-landing.md) for more information.

**Note:** For release notes about the individual products in ServiceNow Vault, see the following topics:

-   [Data Privacy and Discovery release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/data-privacy-discovery-rn-static.md)
-   [Zero Trust Access release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/access-management-rn.md)
-   [Encryption release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/encryption-rn.md)
-   [Log Export Service release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/log-export-service-rn-static.md)

**Important:** For Now LLM Service model updates for each release, see [Model provider updates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-llm-model-updates.md).

## Activation and other requirements

**Note:** ServiceNow Vault is available in the ServiceNow Store. For details, see the following activation information.

-   **Activation information**

    Install the application that fits your needs from the ServiceNow Store.

    If you have a ServiceNow Vault entitlement, install [Vault Suite](https://store.servicenow.com/store/app/84dc26059769c7d41f08bbb8c253af30). Vault Suite automatically installs Vault Console and the plugins for the other products in ServiceNow Vault in a single step.

    To explore the state of your data and see how to protect it, install [Vault Console](https://store.servicenow.com/store/app/fcd8d60a1b47ae94c34d2135624bcb74), which is free to install.

    To use AI capabilities that help you discover, classify, and protect sensitive data, install [ServiceNow Otto for Vault](https://store.servicenow.com/store/app/6632fc1fc333e6545ce25ddf050131df).

    Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

-   **Activating skills, agents, and workflows**

    Starting with the December 2026 release, many AI assets \(generative AI skills, AI agents, agentic workflows, and AI specialists\) will be OFF by default. If you're actively using AI assets, those will remain ON after the upgrade. To turn on generative AI skills use the [AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-a-now-assist-skill.md). To turn on AI agents, agentic workflows, or AI specialists, use [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aias-landing.md).


**Parent Topic:**[ServiceNow AI Platform security release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/now-platform-security-rn-landing.md)

## December 2026

This release of Vault Console version 3.1.2, ServiceNow Otto for Vault version 3.1.3, and Vault Suite version 1.1.3 focuses on fixing issues that affected customers, so you get more reliable workflows, graphs, and guided setup. It also turns AI assets off by default and removes Code Signing graphs from Vault Console.

### What's changed

-   **AI assets off by default**

    Starting with the December 2026 release, many AI assets \(generative AI skills, AI agents, agentic workflows, and AI specialists\) will be OFF by default. If you're actively using AI assets, those will remain ON after the upgrade. To turn on generative AI skills use the [AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-a-now-assist-skill.md). To turn on AI agents, agentic workflows, or AI specialists, use [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aias-landing.md).

-   **Business unit selection in the Protect application sensitive data workflow**

    In the Protect application sensitive data workflow, select a business unit from a list in the ServiceNow Otto panel. Previously, the workflow started from a predefined set of tables for each business unit.

-   **Confirmation before skipping data classification**

    In Guided Vault, skipping the data classification step opens a confirmation dialog before you continue.

-   **Vault Suite application versions**

    Vault Suite version 1.1.3 installs Log Export Service version 3.6.1 and Vault Console version 3.1.2.

-   **Timeouts in the Field encryption and auto generate access policies workflow**

    The Field encryption and auto generate access policies agentic workflow keeps responding when a tool call times out. Previously, a tool call that timed out after 1 minute left the workflow waiting indefinitely.

-   **Links in the Generate Custom Data Pattern workflow**

    In the Generate Custom Data Pattern workflow, all links open in the same interface. Previously, some links opened in Service Portal and others in the classic UI.

-   **Data privacy prompt routing**

    Data privacy prompts outside the scope of the Protect application sensitive data skill are routed correctly. Previously, these prompts were sometimes routed to that skill.

-   **Vault Console role assignment**

    Users with the admin or security\_admin role can assign the `sn_vault_console.vault_console_admin` and `sn_vault_console.vault_console_auditor` roles to other users. Previously, these roles couldn't be assigned.

-   **Complete record counts in home page graphs**

    The Vault Console home page graphs include all matching records. Previously, the graphs included only the first 1,000 records, so counts could be understated.

-   **Classifications page graph**

    The second graph on the Classifications page loads correctly. Previously, the graph didn't load.

-   **Protect data page in Guided Vault**

    In Guided Vault, the Protect data page loads after the classification step and the table is populated. Previously, the page stopped responding and the table stayed empty after a refresh.

-   **Existing data classes in the classification preview**

    In Guided Vault, existing data classes appear under Other Classes in the classification preview. Previously, they didn't appear there.

-   **Classification drilldown pagination and feedback**

    Pagination in the classification drilldown works correctly, and the drilldown shows visual feedback during actions. Previously, pagination had problems and actions gave no feedback.

-   **Data discovery drilldown details**

    The data discovery drilldown shows the job name, the donut chart has a tooltip, and the legend values match the chart. Previously, the job name and tooltip were missing, and the legend values didn't match.

-   **AI Insights graph bars and labels**

    AI Insights graphs show a separate bar for each table, and x-axis labels are no longer blank when a channel name is missing. Previously, tables with the same display name were merged into a single bar.

-   **AI Insights summary availability**

    The AI Insights summary appears only on instances where the skill that generates it is available. Previously, the summary appeared even when the skill wasn't available.

-   **Empty graphs on the Tools page**

    On the Tools page, the Classified data graph under Classification and the Continuous authentication classification status graph under Zero Trust Access show "No data" when no classifications exist. Previously, they showed a message that the visualization wasn't configured.

-   **Security fixes**

    Vault Console version 3.1.2 and ServiceNow Otto for Vault version 3.1.3 include security fixes.


### What's deprecated or removed

-   **Code Signing graphs in Vault Console**

    Vault Console no longer shows Code Signing graphs.

-   **Refresh button on Vault Console graphs**

    The refresh button on Vault Console graphs is no longer available.


## November 2026

Starting with Vault Suite version 1.1.2, Code Signing isn't installed as part of Vault Suite.

### What's changed

-   **Code Signing in Vault Suite**

    Starting with Brazil Patch 2 \(Vault Suite version 1.1.2\), installing Vault Suite no longer installs Code Signing, and Vault Console no longer shows code signing activity metrics. Instances that already have Code Signing installed keep it, and it continues to work as before.


## October 2026

For the October 2026 release of ServiceNow Otto for Vault version 3.1, use an agentic workflow to classify sensitive data across a large table estate without labeling each column by hand, and stay informed about data protection coverage with a monthly Vault coverage report email.

### What's new

-   **[Agentic classification for ServiceNow assets through Workflow Data Fabric](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/now-assist-vault-classify-servicenow-assets.md)**

    Classify sensitive data across a large table estate without labeling each column by hand. Select a category of ServiceNow assets in the Data Catalog, and the agent recommends a data class for each column in scope, with the reason for each recommendation. Recommendations are based on schema metadata, such as table and column names and any existing classifications. Review the recommendations and then confirm to apply them. The classifications appear on the data assets after the next ServiceNow metadata collector run.

-   **[Vault coverage report email](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/vault-email-notifications.md)**

    Stay informed about how much of your sensitive data is protected with a Vault coverage report email. Active administrators receive it on the last Monday of each month. The email is sent only when Vault finds sensitive columns on your instance.


### What's changed

-   **[Vault onboarding email design](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/vault-email-notifications.md)**

    The Vault onboarding email uses an updated template design.


## Brazil Early Availability

ServiceNow Vault reduces the effort of monitoring and protecting sensitive data, adding AI-generated Insights, and log export monitoring to Vault Console, generating module access policies as part of field encryption, and applying Zero Trust Access default policies on install.

### What's new

-   **[AI-generated security posture summary](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/vault-insights.md)**

    Reduce the time you spend interpreting individual charts by reading an AI-generated summary of your data security, with a recommended next step for each area. Insights appears at the top of the Vault console home page and reports on data discovery, classification, and data protection.

-   **Field encryption and auto-generate access policies agentic workflow**

    Keep encrypted fields readable for the roles that need them by creating the module access policies as part of field encryption. Request encryption for a table field, review the roles that currently have access to it, and confirm the final list. The workflow creates a module access policy for each confirmed role and then encrypts the field, so you no longer review access control lists or Access Observer logs to build the role list yourself.

-   **[Zero Trust Access default policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/vault-default-policies-configs.md)**

    Protect access to data from the start by automatically applying default step-up authentication policies when you install Zero Trust Access with ServiceNow Vault. Review these default policies at any time from Vault Console.

-   **[Log Export Service export monitoring widget](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/vault-tools.md)**

    Monitor your instance's log export activity by tracking total data exported over the past six months, the topics that export the most data, and the data exported by each topic so far in the current month.

-   **[ServiceNow Vault in Admin Home](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/install-vault-suite.md)**

    Discover and install ServiceNow Vault from Admin Home. Instances with a ServiceNow Vault entitlement show a ServiceNow Vault tile, where an administrator can install Vault Suite and then open the Vault Console from the Configuration Console.

-   **Vault onboarding email notification**

    Receive an email notification when ServiceNow Vault onboarding completes on your instance.


### What's changed

-   **[ServiceNow Otto name change](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/now-assist-vault-landing.md)**

    ServiceNow Otto introduced AI on the platform. As that experience has evolved, there's a new name for the experience. ServiceNow Otto® is the conversational AI platform integrated into ServiceNow workflows. It provides agentic capabilities, supports multimodal interactions across web, mobile, and messaging channels, and enables autonomous orchestration for cross-system workflows.

-   **Role masking in the Access Observer and Field Encryption workflows**

    The security\_admin role isn't part of the sn\_vault\_console.vault\_console\_admin role. To use the Access Observer and Field Encryption agentic workflows, assign the security\_admin role to sn\_vault\_console.vault\_console\_admin users, and then elevate to security\_admin.

-   **Default policy naming**

    Default policies provisioned for field encryption, data privacy, Zero Trust Access, and Log Export Service are prefixed with Vault by Default, so you can distinguish policies that ServiceNow provisioned from policies your organization created.


### What's deprecated or removed

-   **Now LLM Service**

    Starting with the September 2026 release, Gemma 4 joins our growing portfolio of open-weight models available through Now LLM Service. The latest industry advancements are available alongside sovereignty-focused options. All models are hosted and governed by ServiceNow with the same infrastructure and data protections. Older models will remain available for existing published AI skills, agents, and agentic workflows, but will no longer be available for new development or configuration. For details, see the [KB3066214: ServiceNow Otto Model Upgrades](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3066214) article in the Now Support Knowledge Base.


