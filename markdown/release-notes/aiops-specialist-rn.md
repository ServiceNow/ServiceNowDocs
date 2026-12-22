---
title: AIOps AI Specialist release notes
description: The ServiceNow ITOM AIOps AI specialist is an AI-powered team member that handles routine alert triage, so your operators can focus on alerts that need human judgment. See the following sections for release notes by version.The AIOps AI specialist now supports investigations using external observability tools. AI features are off by default for new users.The AIOps AI Specialist for is an AI-powered team member that handles routine alert triage for your operators. The November 2026 is its first general release.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/aiops-specialist-rn.html
release: brazil
topic_type: topic
last_updated: "2026-10-13"
reading_time_minutes: 3
keywords: [AI specialist, AIOps, release notes, AI Specialist, AIOps, October 2026, release notes]
breadcrumb: [ITOM AIOps release notes, IT Operations Management release notes, Product release notes]
---

# AIOps AI Specialist release notes

The ServiceNow® ITOM AIOps AI specialist is an AI-powered team member that handles routine alert triage, so your operators can focus on alerts that need human judgment. See the following sections for release notes by version.

## About AIOps AI Specialist

-   The AIOps AI Specialist triages incoming alerts, finds the root cause, assesses service impact, and surfaces remediation options without waiting for an operator to start the process.
-   The AIOps AI Specialist deflects insignificant or noise alerts so your team's queue stays focused on alerts that matter.
-   Operators make the final decisions. The AIOps specialist does not make autonomous changes to your environment, and every remediation action requires an operator to activate it.
-   The AIOps AI Specialist is onboarded like a human operator, with a name, a team assignment, and the Operator role. Its activity appears on the dashboard alongside your human operators.
-   Supervisors can monitor alert activity, review alerts closed by the AIOps AI Specialist, and track AI efficiency from the AIOps home page and the AI supervising tab.

For detailed information, see the following documentation:

-   [Autonomous Workforce](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-workforce.md)
-   [AI specialists](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-ai-specialist.md)
-   [ITOM AIOps specialists](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/now-assist-itom-specialists.md)

## Activation and other requirements

-   **Activation information**

    Install the AIOps Experience \[sn\_sow\_aiops\] plugin and the AIOps AI Specialist \[sn\_ai\_aiops\_force\] plugin.

    Role required to enable AI Experience: admin. Role required to onboard and configure the AIOps AI Specialist: evt\_mgmt\_admin or evt\_aiops\_manager.

    Starting with the December 2026 release, many AI assets \(generative AI skills, AI agents, agentic workflows, and AI specialists\) will be OFF by default. If you're actively using AI assets, those will remain ON after the upgrade. To turn on generative AI skills use the [AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-a-now-assist-skill.md). To turn on AI agents, agentic workflows, or AI specialists, use [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aias-landing.md).


**Parent Topic:**[ITOM AIOps release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/itom-aiops-rn.md)

## Version 3.0.3

The AIOps AI specialist now supports investigations using external observability tools. AI features are off by default for new users.

### What's new

-   **Investigate with observability tools**

    Gather additional context from the observability tool that generated an alert, such as Datadog or Dynatrace, to help the specialist summarize findings, assess impact, and recommend next steps. To use this capability, turn on **Investigate with observability tools** and configure observability tool connections for the specialist. See [Configure task modules for the AIOps AI Specialist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/configure-task-modules-ai-specialist.md) and [Configure observability tool connections for ITOM AI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/configure-integration-agents-for-now-assist.md) for more information.


### What's changed

-   **AI features off by default**

    Starting with the December 2026 release, many AI assets \(generative AI skills, AI agents, agentic workflows, and AI specialists\) will be OFF by default. If you're actively using AI assets, those will remain ON after the upgrade. To turn on generative AI skills use the [AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-a-now-assist-skill.md). To turn on AI agents, agentic workflows, or AI specialists, use [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aias-landing.md).


## Version 3.0.0

The AIOps AI Specialist for is an AI-powered team member that handles routine alert triage for your operators. The November 2026 is its first general release.

### What's new

-   **[ITOM AIOps specialists](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/now-assist-itom-specialists.md)**

    Add an AIOps AI Specialist to your team to handle routine alert triage, so operators can focus on alerts that need human judgment. The AIOps AI Specialist triages alerts within the scope you define, deflects insignificant alerts, and runs root cause and impact analysis. It also suggests remediation options that an operator must activate. The AIOps specialist does not make autonomous changes to your environment. Operators review its findings and make the final decisions. The AIOps AI Specialist holds the Operator role and is onboarded like a human team member.


