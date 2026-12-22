---
title: Configuring AI skills and agentic workflows for ServiceNow Otto for Security Incident Response \(SIR\)
description: Use AI Admin Hub to activate AI skills and AI Agent Studio to activate agentic workflows and AI agents for ServiceNow Otto for Security Incident Response \(SIR\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/security-management/security-incident-response/configuring-now-assist-for-security-operations.html
release: australia
product: Security Incident Response
classification: security-incident-response
topic_type: concept
last_updated: "2026-12-09"
reading_time_minutes: 6
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Configure, Security Incident Response Workspace, Security Incident Response, Enterprise security case management applications, Security Operations]
---

# Configuring AI skills and agentic workflows for ServiceNow Otto for Security Incident Response \(SIR\)

Use AI Admin Hub to activate AI skills and AI Agent Studio to activate agentic workflows and AI agents for ServiceNow Otto for Security Incident Response \(SIR\).

## Licensing, security controls, and data sharing

**Note:** Depending on your license, you will have access to certain application features, generative AI skills, agentic workflows, and AI agents. For more information, see [ServiceNow product tiers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/ai-native-sku-overview.md).

The ServiceNow Otto for Security Incident Response \(SIR\) application is supported in the Security Incident Response Workspace and in the legacy Core UI \(UI16\).

For the supported versions and required applications, see [Supporting information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/now-assist-for-security-incident-response-sir/supporting-information-now-assist-security-incident.md).

Agentic workflows and their AI agents use [role masking](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/implement-aias-security-new.md) to determine which users can access them. Ones installed with your applications have specific roles that come included with the application. If you select **Users with specific roles** for user access, you must configure the security controls to include these roles. For the instructions to change the security controls, see [Define security controls for an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/define-sec-controls-aw.md).

By sharing data with the ServiceNow® AI development program, you provide relevant data to help improve prediction accuracy, improve user experience, tailor products to your business needs, and reduce hallucinations for your activated ServiceNow Otto skills.

You can opt an ServiceNow instance out of data sharing in AI Admin Hub. See [Opt out of data sharing for Now Assist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/opt-out-of-data-sharing-for-now-assist.md). Repeat the opt-out process for all instances that use the ServiceNow Otto functionality.

## AI assets activation

**Important:** Beginning with the December 2026 release, generative AI skills, AI agents, agentic workflows, and AI specialists are turned OFF by default.

Activate generative AI skills in AI Admin Hub. Activate agentic workflows and their AI agents in AI Agent Studio.

If you upgrade from an earlier release, the skills, AI agents, and agentic workflows that were active on your instance remain active after the upgrade. After a new installation, you must activate each skill, AI agent, and agentic workflow that you need to use.

## AI assets configuration

To configure ServiceNow Otto for Security Incident Response \(SIR\), complete the following tasks:

1.  [Install AI plugins in AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/install-now-assist-feature-plugins.md).

    Install the ServiceNow Otto for Security Incident Response \(SIR\) application \(sn\_sec\_gen\_ai\) and the Security Incident Response Core \(sn\_si\) application.

    **Note:** When you update the ServiceNow Otto for Security Incident Response \(SIR\) application, its dependency applications are automatically updated.

2.  [Activate the ServiceNow Otto panel standard chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/activate-now-assist-panel.md).

    The ServiceNow Otto for Security Incident Response \(SIR\) agentic workflows run in the ServiceNow Otto panel.

3.  Activate the generative AI skills in AI Admin Hub.

    For the procedure, see [Activate an AI skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/configure-a-now-assist-skill.md).

4.  Activate the agentic workflows and their AI agents in AI Agent Studio.

    For the procedure, see [Activate an agentic AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/activate-aia-new.md). After you activate an agentic workflow, add the ServiceNow Otto panel as a channel. See [Select channels for an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/channels-access-aw-new.md).

    **Important:** By default, agentic workflows and AI agent records are read-only. To modify an agentic workflow, duplicate it and activate the duplicate. See [Duplicate an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/clone-aia-usecase.md).

5.  Configure the actions to be available in the ServiceNow Otto context menu from AI Admin Hub &gt; AI Experiences.

<table id="table_sir_ai_asset_map"><thead><tr><th>

AI asset type

</th><th>

AI assets

</th><th>

Where to activate

</th></tr></thead><tbody><tr><td>

Generative AI skills

</td><td>

-   Security incident summarization
-   Resolution notes generation
-   Security operations metrics analysis
-   Security incident recommended actions
-   Correlation insights generation
-   Post incident analysis
-   Generate content for shift handover
-   Security incident resolution plan
-   Security incident quality assessment

 **Note:** The following skill configurations set up the available actions in the context menu of a security incident or quality assessment form:

-   Security Incident Resolution Notes NACM Config
-   Post incident analysis NACM config
-   Quality Assessment Report NACM

</td><td>

AI Admin Hub &gt; AI Skills**Note:** Activate the context menu configurations from AI Admin Hub &gt; AI Experiences.

</td></tr><tr><td>

Agentic workflows and their AI agents

</td><td>

-   Wrap up security incident
-   Resolve security incident
-   Security Incident 360
-   Analyze security operations metrics
-   Generate SIR Shift Handover Report

 For the AI agents in each agentic workflow, see [Using agentic AI workflows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/security-incident-response/using-now-assist-ai-agents-sir.md).

</td><td>

AI Agent Studio

</td></tr></tbody>
</table>-   **[Inputs and triggers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/security-incident-response/input-triggers-now-assist-security-incident.md)**  
You can configure some of the inputs or triggers for a generative AI skill. Inputs or triggers permit you to determine how and when a skill is used.
-   **[Configure the Security incident quality assessment skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/security-incident-response/config-quality-assessment-skill.md)**  
Add natural language rule sets to the Security incident quality assessment skill. Security analysts use these rules to generate a quality assessment report for security incidents.
-   **[Configure the Security incident resolution plan skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/security-incident-response/config-resolution-plan-skill.md)**  
Add your existing runbooks to the resolution plan generation skill. The runbooks provide additional context to the resolution plan generation skill.

**Parent Topic:**[Configuring SIR Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/security-incident-response/configuring-security-incident-response-workspace.md)

**Related topics**  


[Setup for the UI Builder]()

[Set up view of SIR Records]()

[Configure SI design time investigation]()

[SIR Workspace Related Records]()

[Define the new Risk Score Calculator Rules]()

[Configure Shift Handover]()

[Security Incident Response conference call integration]()

[Configure report templates in Security Incident Response]()

[On-Call scheduling in Security Incident Response]()

[Category management in Security Incident Response]()

[View and update Security Incident Response system properties]()

[Create quick filters for Security Incidents and Response Tasks lists]()

[Timeline in Security Incident Response Workspace]()

