---
title: Suggest potential risks workflow
description: The Suggest potential risks workflow uses AI to identify and consolidate risks from multiple sources. It replaces manual, workshop-based risk discovery with a faster, more consistent, and data-driven process that stays current with new regulations and trends.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-risk-management-workspace/suggest-potential-risks-workflow.html
release: brazil
product: GRC: Risk Management Workspace
classification: grc-risk-management-workspace
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [AI in Risk Management, Explore, Risk Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Suggest potential risks workflow

The Suggest potential risks workflow uses AI to identify and consolidate risks from multiple sources. It replaces manual, workshop-based risk discovery with a faster, more consistent, and data-driven process that stays current with new regulations and trends.

## Suggest potential risks workflow overview

The Suggest potential risks workflow uses AI to identify and consolidate risks from multiple sources, streamlining discovery and providing a comprehensive, ready-to-triage risk list. It automates manual risk discovery processes, staying up to date with new regulations and trends, and reducing duplication and inconsistencies. The Risk Suggestion AI Agent analyzes the entity and identifies relevant risks from various sources, consolidating them into a reviewable list. Risk managers can review the suggested risks, confirm their validity, and promote them to the risk register for further assessment and prioritization.

To use this feature, ServiceNow Otto for IRM and any Workspace must be installed. Users with the sn\_grc\_sharegenai.risk\_suggestion\_aiagent\_user role can use the conversational assistant embedded in the Now Assist panel to discover risks.

The Suggest potential risks workflow supports the identification, evaluation, and prioritization of risks related to a specific entity. It combines information provided by the user, internal entity data, internal risk statement list, and relevant external sources to identify relevant risks for the entity.

The **Risks** tab on the entity record page displays the following options in a vertical layout:

-   **Directly related risks**: Lists all risks that are directly associated with the entity.
-   **Suggested risks**: Lists all risks suggested by the Risk Suggestion AI Agent.
-   **All risks**: Lists all directly related risks and downstream risks.

\[Omitted image "risk-identification-agent.png"\] Alt text: Risk identification in Now Assist panel.

## Suggest potential risks workflow benefits

The benefits are as follows:

-   Accelerates risk discovery by replacing manual, workshop-based identification with an AI-guided process.
-   Keeps pace with evolving regulations and industry trends through continuous updates from internal, industry, and external sources.
-   Saves time by pulling entity context and preparing a ready-to-triage risk list in one place.
-   Simplifies the user experience through a conversational assistant embedded in the Now Assist panel.

**Note:** This use case is optimized for large-scale model providers that support advanced multi-step reasoning, strong instruction adherence, and reliable structured data handling. For best results, use a supported model provider such as Azure OpenAI \(default\), Google Gemini, or Anthropic Claude. Now LLM is not optimized for this use case. For more information, see [KB2804715](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB2804715)

**Related topics**  


[Activate agentic workflows in ServiceNow Otto for Integrated Risk Management \(IRM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/activate-agentic-workflows.md)

[Identify risks for an entity using ServiceNow Otto for IRM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/identify-risks-for-entity.md)

