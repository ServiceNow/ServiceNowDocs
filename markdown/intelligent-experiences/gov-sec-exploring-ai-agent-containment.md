---
title: AI agent containment using kill switch protocol manually
description: Explore how deactivating AI agents in Super Intelligence Control Tower works to enforce guardrails and help improve your security posture.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/gov-sec-exploring-ai-agent-containment.html
release: brazil
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 2
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Explore, Managing AI asset security, Govern AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# AI agent containment using kill switch protocol manually

Explore how deactivating AI agents in Super Intelligence Control Tower works to enforce guardrails and help improve your security posture.

AI agents operate as autonomous actors across the enterprise, frequently with elevated or administrative privileges. AI agent containment using kill switch protocol gives you the ability to immediately contain an AI agent across the connected enforcement points that you configured.If the agent has an AI Passport, that's revoked too. When you reinstate the agent, a request to reinstate the AI Passport is sent.

To deactivate or reinstate an AI agent, you need the sn\_ai\_governance.ai\_steward role.

Control enforcement points \(CEPs\) are part of AI agent containment. CEPs can be identity providers, AI agent runtimes, or infrastructure platforms. Supported AI agent platforms are AWS Bedrock, AWS Bedrock AgentCore, Azure AI Foundry, Gemini Enterprise Agent Platform \(agents with a unique identity only\), and ServiceNow AI agents. The supported identity provider is Okta.

When you contain an AI agent, Control Tower issues revocation requests and confirms enforcement completion from each configured CEP before declaring the agent contained. If you have a connected identity provider, the agent's credentials are revoked.

## Example: Malicious activity by an AI agent

An AI steward receives a tip from a vendor that an AI agent integrated with their platform is generating suspicious API calls. The steward opens the Security page of Control Tower and notices a critical security event involving the AI agent. Upon viewing the AI asset, Control Tower alerts the steward that malicious activity was detected. Traceloop data and control enforcement points \(CEPs\) provide a summary of the agent behavior.

\[Omitted image "gov-sec-malicious-activity.png"\] Alt text: Malicious activity evidence shown for an agent.

The system suggests that the next best action is to deactivate the AI agent. The analyst deactivates the AI agent and sees confirmation in the agent containment log that the AI agent's credentials were revoked in Okta, and the agent was deactivated in AWS Bedrock, and its AI Passport \(if it exists\) was revoked.

## Audit and compliance

Every containment action including the CEP-by-CEP confirmation, produces a complete, immutable audit trail shown in the agent containment list. This audit record can help satisfy compliance documentation requirements.

## Next steps

To configure and use AI agent containment with kill switch protocol, see [Configure manual AI agent containment using kill switch protocol](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-configure-ai-agent-containment.md) and [Contain AI agents manually using kill switch protocol](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-manage-ai-agents-using-kill-switch-protocol.md).

**Parent Topic:**[Exploring security](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-exploring.md)

