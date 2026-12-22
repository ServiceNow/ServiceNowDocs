---
title: Agent Client Collector Framework reference
description: Reference topics provide additional information about mapping and fine-tuning application services using Agent Client Collector Framework lists and forms.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/agent-client-collector/agent-client-collector-reference.html
release: australia
product: Agent Client Collector
classification: agent-client-collector
topic_type: reference
last_updated: "2026-03-12"
reading_time_minutes: 4
breadcrumb: [Agent Client Collector reference, Agent Client Collector, IT Operations Management]
---

# Agent Client Collector Framework reference

Reference topics provide additional information about mapping and fine-tuning application services using Agent Client Collector Framework lists and forms.

-   **[Agent Client Collector user roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/acc-users.md)**  
Administrators can assign user roles to grant access to the Agent Client Collector. The following standard roles for the Agent Client Collector Framework \(ACC-F\) are included in the ServiceNow system with the Agent Client Collector installed on it.
-   **[Agent Client Collector Framework default checks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/acc-framework-checks-policies.md)**  
Agent Client Collector Framework provides default checks with the base system.
-   **[Agent Client Collector diagnostic self tests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/acc-agent-self-tests.md)**  
The following table describes each diagnostic self-test that runs in the Agent Self Test Run \(`sn_agent_self_test_run`\) table.
-   **[Agent Client Collector performance and footprint for URL monitoring](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/acc-footprint-url-monitoring.md)**  
The following tables display the agent performance KPIs and its footprint on the host during URL monitoring data collection execution on different operation systems.
-   **[Agent Client Collector certificate revocation reasons](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/certificate-revocation-reasons.md)**  
The following table lists and describes the possible reasons for revoking an Agent Client Collector certificate to stop communication between the agent and ITOM cloud services.
-   **[Agent Client Collector check definition page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/check-definition-form.md)**  
The fields to be configured on the Check Definition page, when creating a check definition.
-   **[Agent Client Collector data collection properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/acc-data-collection-properties.md)**  
Description of the properties that determine the behavior of Agent Client Collector data collection.
-   **[Agent Client Collector policy collection properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/acc-policy-collection-properties.md)**  
Description of the properties that determine the behavior of Agent Client Collector policy collection.
-   **[Agent Client Collector Framework configuration properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/acc-framework-configuration-properties.md)**  
Description of the properties that determine the behavior of Agent Client Collector Framework configuration.
-   **[Agent Client Collector data collection tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/acc-data-collection.md)**  
Agent Client Collector performs data collection based on the scoped apps that you've installed. Agent Client Collector Framework performs basic data collection, and Agent Client Collector for Visibility Content performs enhanced data collection.
-   **[Account commands for LocalService, LocalSystem, and gMSA during Windows installation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/gmsa-and-local-account-commands.md)**  
When installing an agent on a Windows host using a LocalService, LocalSystem, or gMSA account, you must run msi commands to enable the accounts.
-   **[Verify API is associated with a live agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/acc-api-live-agent.md)**  
Call the AgentNowHandler.hasAgent API to determine if the CI is associated with a live agent. The API gets a sys\_id of the CI and returns a true/false result.
-   **[Configuration file options](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/acc-yml-options.md)**  
Options available in the `acc.yml` configuration file.
-   **[Allow list interaction matrix](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/allow-list-interaction-matrix.md)**  
The allow list interaction matrix describes the system behavior based on the configured allow list options.
-   **[Synchronization properties for validating Agent Client Collector plugins](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/plugin-validation-reference.md)**  
Use the following properties when synchronizing public certificates from the MID Server to the Agent Client Collector.
-   **[Agent Client Collector statuses](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/agent-statuses.md)**  
The following table lists and describes the Agent Client Collector statuses.
-   **[Agent Client Collector log levels](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/acc-logs-reference.md)**  
The following table displays the available log levels which indicate the severity of Agent Client Collector events.
-   **[Agent Client Collector log rotation parameters](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/acc-log-rotation-reference.md)**  
If Agent Client Collector logs get too large, they can drain system resources. To ensure system efficiency, configure parameters in the `acc.yml` file by which to rotate logs out of the system's storage \(Windows default location = `C:\ProgramData\ServiceNow\agent-client-collector\config\acc.yml`. Linux default location = `/etc/servicenow/agent-client-collector/acc.yml`\).
-   **[Agent Client Collector CPU protection thresholds](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/acc-set-silent-reference.md)**  
When an agent meets the configured thresholds specified in the agent's `acc.yml` file, it enters CPU protection mode, either for an individual check or for all checks. Agents in CPU protection mode appear in the agent logs with the syntax `Agent Protection`.
-   **[Golden image structure and modularity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/golden-image-structure-modularity.md)**  
The following table outlines the structure and modularity of the golden image mode for cloning agents, based on the operating system \(OS\) in use.
-   **[Agent Client Collector health instance scan checks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/acc-instance-scan-checks.md)**  
The Agent Client Collector \(ACC\) health instance scan suite includes checks that detect anomalies and issues on your instance. Use this reference to identify what each check does and when it applies.
-   **[Agent onboarding configuration settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/acc-onboarding-config-settings.md)**  
The settings you can customize when generating an Agent Onboarding installation plan. Toggle settings to activate and enable customization.
-   **[Agent installation plan steps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/agent-installation-plan-steps.md)**  
After you complete agent onboarding, the system generates an installation plan. The following table describes each step in the plan and the commands or actions required.
-   **[Agent Client Collector upgrade properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/acc-agent-upgrade-properties.md)**  
System properties that control Agent Client Collector upgrade behavior, including the target version, rate limits, retry logic, and timeouts.
-   **[Agent Client Collector upgrade error codes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/acc-agent-upgrade-errors.md)**  
Error codes generated during Agent Client Collector upgrades, with descriptions and resolution steps.
-   **[Allow list troubleshooting](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/allow-list-troubleshooting.md)**  
Use the troubleshooting scenarios and error codes to diagnose and resolve allow list issues that cause Agent Client Collector checks to fail.
-   **[Supported platforms for Agent Client Collector auto-upgrade](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/acc-agent-upgrade-platforms.md)**  
Operating systems and package types supported for Agent Client Collector auto-upgrade, and the minimum agent version required.
-   **[MSI installation parameters](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/msi-installation-parameters.md)**  
The following table describes the MSI parameters used when preparing an agent for installation on a gold image and used with a non-persistent virtual desktop infrastructure \(NPVDI\) machine.

**Parent Topic:**[Agent Client Collector reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/agent-client-collector/acc-reference.md)

