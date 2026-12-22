---
title: AI agents and agentic workflows with USEM
description: Use AI agents to complete your tasks autonomously.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/security-management/using-now-assist-ai-agents-vr.html
release: australia
topic_type: concept
last_updated: "2026-12-10"
reading_time_minutes: 5
keywords: [AI agents, agentic AI]
breadcrumb: [ServiceNow Otto for Unified Security Exposure Management, Security Operations]
---

# AI agents and agentic workflows with USEM

Use AI agents to complete your tasks autonomously.

## AI agents

**Note:** Depending on your license, you will have access to certain application features, generative AI skills, agentic workflows, and AI agents. For more information, see [ServiceNow product tiers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/ai-native-sku-overview.md).

**Important:** Beginning with the December 2026 release, generative AI skills, AI agents, agentic workflows, and AI specialists are turned OFF by default.

There might be AI agents installed on your instance that are not used in agentic workflows. To learn how to see all agents that are available to you, see [Find AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/find-ai-agents.md).

<table id="table_ps4_3rn_klc"><thead><tr><th>

AI agent

</th><th>

Description

</th><th>

Users

</th></tr></thead><tbody><tr><td>

Vulnerability exposure analysis AI agent**Note:** AI validation findings mitigation agent has been replaced by the Vulnerability exposure analysis AI agent

</td><td>

Helps users review AI validation findings, explains the active guardrails that mitigate them, defers the findings, and creates an exception rule to automatically defer similar findings in the future.

</td><td>

Vulnerability analysts, Chief Information Security Officers \(CISOs\)

</td></tr><tr><td>

Vulnerability exposure analysis AI agent**Note:** The CISA vulnerability analysis AI agent has been replaced by the Vulnerability exposure analysis AI agent

</td><td>

Checks for newly posted Cybersecurity and Infrastructure Security Agency \(CISA\) known exploited vulnerabilities \(KEVs\) and tells users whether their environment is affected.

</td><td>

Vulnerability managers and analysts

</td></tr><tr><td>

Data analysis agent

</td><td>

Answers data questions by querying tables, counting and aggregating records, and inspecting table schemas. The agent is read-only and doesn't modify data. It also recognizes when a published analysis skill matches the user's intent. The Data analysis agent must be activated for the Security Exposure 360 agentic workflow. To verify it is activated, follow the steps listed in [Activate a USEM AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/activate-ai-agent.md). This AI agent helps answer data questions for the Security Exposure 360 agentic workflow by querying tables, counting and aggregating records, and inspecting table schemas. The agent operates as read-only and doesn't modify data. It also recognizes when a published analysis skill matches the user's intent.

</td><td>

Vulnerability managers, vulnerability admins, and analysts

</td></tr><tr><td>

Remediation compliance analysis AI agent

</td><td>

Provides insights into remediation target and SLA compliance for vulnerable items, including how many targets were met or missed. It can break down the results by attributes such as severity, assignment group, and CI class, and compare two months.

</td><td>

Vulnerability managers and analysts

</td></tr><tr><td>

VR data retrieval agent

</td><td>

Answers questions about Vulnerability Response and Application Vulnerability Response data by constructing and running table queries from natural language.

</td><td>

Vulnerability \(host\) and Application Vulnerability Response \(AVR\) managers, admins, and analysts

</td></tr><tr><td>

Vulnerability exposure analysis AI agent

</td><td>

Assesses vulnerability exposure for a business service or configuration item \(CI\) and the impact of a specific vulnerability on your environment.

</td><td>

Vulnerability managers and analysts

</td></tr><tr><td>

Vulnerability exposure analysis AI agent**Note:** Watch topic creation AI agent has been replaced by the Vulnerability exposure analysis AI agent

</td><td>

Creates watch topics to monitor one or more vulnerabilities or configuration items \(CIs\).

</td><td>

Vulnerability managers and analysts

</td></tr></tbody>
</table><table id="table_lpw_nx2_r2c"><thead><tr><th>

Agentic workflow name

</th><th>

Description

</th><th>

Available AI agents

</th><th>

Supported workspaces

</th></tr></thead><tbody><tr><td>

Security Exposure 360

</td><td>

[Evaluate vulnerability exposure with Security Exposure 360](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/now-assist-review-vulnerability-exposure-data.md).Vulnerability analysts and remediation owners can enter questions in plain language and receive comprehensive answers about all types of findings that include host, container, and test results vulnerabilities.

</td><td>

Data analysis agent

</td><td>

Legacy and Unified Security Exposure Management \(USEM\)

</td></tr><tr><td>

Guardrails detector agentic workflow

</td><td>

[Manage potential AI exposures](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/exploring-ai-security-exposure.md)Use the AI agent to ask about the guardrails that were identified by the AI skill component in the AI Guardrails Helper. Automatically defer findings with existing mitigations in the form of guardrails, or create exception rules to auto-defer future findings.

</td><td>

Review AI validation findings and their guardrails AI agent and agentic workflow

</td><td>

Unified Security Exposure Management \(USEM\)

</td></tr><tr><td>

Assess vulnerability exposure

</td><td>

[Assess your vulnerability exposure](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/assess-exposure-vr-aiagent.md)-   Determine if your configuration items \(CIs\) and business services are exposed to known vulnerabilities.
-   Determine the potential impact that a specific vulnerability might have throughout your environment.
-   Check CIs for any new Cybersecurity and Infrastructure Security Agency \(CISA\) exploitable \(zero-day\) vulnerabilities.
-   Create watch topics in the Vulnerability Manager workspace to remediate vulnerable items.

</td><td>

Vulnerability exposure analysis AI agent

</td><td>

Legacy and Unified Security Exposure Management \(USEM\)

</td></tr><tr><td>

Retrieve vulnerability and exposure data

</td><td>

[Retrieve Vulnerability and exposure data with generative AI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/retrieve-vr-data.md).Ask questions in natural language to help you quickly retrieve vulnerability and exposure data across legacy sources and Unified Security Exposure Management \(USEM\).

</td><td>

Retrieve VR data agent

</td><td>

Legacy and Unified Security Exposure Management \(USEM\)

</td></tr><tr><td>

Analyze vulnerability remediation status

</td><td>

[Analyze vulnerability remediation status](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/sla-targets-vr-aiagent.md)-   Gain insights into your compliance metrics and statistics for how well you're meeting remediation target dates on vulnerable item \(VIT\) records.
-   View your monthly VIT record remediation totals and identify missed targets.
-   Break down remediation data on VITs by **Severity**, **Assignment group**, **Configuration item**, and **Vulnerability** for your monthly Service Level Agreement \(SLA\) compliance reviews.

</td><td>

Remediation compliance analysis AI Agent

</td><td>

Legacy and Unified Security Exposure Management \(USEM\)

</td></tr></tbody>
</table>**Important:** By default, all agentic workflows and AI agent records are read-only.

To modify an agentic workflow, you must first [duplicate the agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/clone-aia-usecase.md), and then proceed with the following steps:

-   AI agents and AI skills included with the ServiceNow Otto for Unified Security Exposure Management application are deactivated by default.
-   If required, you can add a trigger to invoke the agentic workflow automatically.
-   See [Activate an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/now-assist-vr-acticvate-agentic-workflow.md) for more information.
-   See [Unified Security Exposure Management AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/usem-ai-agents-overview.md) for more information.

