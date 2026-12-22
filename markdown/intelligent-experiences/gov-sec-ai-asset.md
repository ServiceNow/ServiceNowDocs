---
title: Governing AI asset security
description: Get a snapshot of your AI asset's security posture and visualize how your asset relates to other agentic assets in your enterprise in the AI agent map in Super Intelligence Control Tower.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/gov-sec-ai-asset.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 4
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Working with AI asset records, Discover and manage AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Governing AI asset security

Get a snapshot of your AI asset's security posture and visualize how your asset relates to other agentic assets in your enterprise in the AI agent map in Super Intelligence Control Tower.

When you open an AI asset record, the **Security** tab shows the AI asset security score, access issues, security events, and its access posture, based on whether the asset was given elevated privileges or has been dormant \(inactive\) for over 90 days.

It also shows the AI agent map which illustrates how the AI asset relates to other managed AI agents, agentic workflows, providers, and tools across your enterprise. For AI models, the Security tab shows the AI asset security score, security events, and the AI agent map only.

Get details for each metric area by selecting the arrow in the upper-right corner of each metric. If there's no data available for the asset, metrics don't show on the page.

## AI asset security score

The AI asset security score is a measure of the health of your AI asset in terms of access issues, privileged AI agents, dormant AI systems, output deviation, PII detection, and other criteria. Users should actively manage and review their agent assets and not rely solely on this AI asset security score.

For more information, see [Configure the AI asset security score](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-configure-score.md).

## Access issues

The number of access issues encountered by this AI asset for the last 24 hours, by default. For example, the AI agent couldn't access a database field.

AI agents with access issues may be unable to complete their workflows due to the access issue.

Access issues can also be due to misconfiguration or potentially malicious acts by an agent.

## Security events

The number of security events associated with the AI asset for the last 24 hours, by default.

An AI asset security event is an occurrence that involves a potential threat to your environment's security. For example, if a credit card number is detected in LLM output \(output PII violation\), or if a user replaces an LLM prompt with a malicious prompt designed to obtain a user's password \(prompt injection\). Each AI asset security event has a threat type assigned.

You can choose how security event severity and insights are determined. For more information, see [Configure security event severity and insights](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-configure-security-analyzer-agent.md).

## Access posture

Whether the asset was given elevated privileges or has been dormant for the time period shown, expressed in Coordinated Universal Time \(UTC\).

-   **Privileged**

    The AI agent has elevated permissions, such as an agent with admin or security admin permissions that can perform critical actions. Some workflows require that AI agents have elevated permissions to complete.

    An external AI agent is privileged if it has write, modify, or delete access to systems or data. For example, access to cloud infrastructure, IAM configurations, secrets managers, key management services, production databases, or security configurations.

-   **Dormant**

    The AI agent has been inactive for 90 days or longer. Review dormant AI agent permissions to reduce security risk.


## AI agent containment

If a security event of any severity is detected for an AI agent in the Agentic AI category, a banner appears on both the asset's **Overview** tab and its **Security** tab, letting you take action directly from the asset record.

Select **View containment options** on the banner to open a side panel showing recent critical events for the asset and a **Deactivate** action. Deactivating the asset triggers AI agent containment using kill switch protocol; you can track progress from the banner and retry the operation if it fails or partially completes. After the underlying issue is resolved, you can reinstate the asset. For details, see [Contain AI agents manually using kill switch protocol](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-manage-ai-agents-using-kill-switch-protocol.md).

An AI agent can also be contained automatically when a Threat Response policy detects a matching threat. For details, see [Threat Response policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-threat-response.md).

## AI agent map

The agent map is an interactive node map showing the relationships of your AI agents, agentic workflows, and tools across your enterprise. You can use the map to review these relationships and AI asset details. When you expand the map, you can filter by agents and agentic workflows.

For more information, see [Discover your agent network with the map](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-sec-use-map.md).

**Parent Topic:**[Working with AI asset records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-managing-ai-assets.md)

