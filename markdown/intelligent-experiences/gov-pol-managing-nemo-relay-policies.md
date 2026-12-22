---
title: Managing NeMo Relay policies
description: Create and manage Gate policies that block the tools an AI agent can call, enforced by NVIDIA NeMo Relay on your users' devices.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/gov-pol-managing-nemo-relay-policies.html
release: brazil
topic_type: concept
last_updated: "2026-12-03"
reading_time_minutes: 1
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, Policies, Gate, NeMo Relay, tools, manage NeMo Relay policies]
breadcrumb: [Controlling AI asset usage, Govern AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Managing NeMo Relay policies

Create and manage Gate policies that block the tools an AI agent can call, enforced by NVIDIA NeMo Relay on your users' devices.

## Managing NeMo Relay policies workflow

NeMo Relay runs on your users' devices and enforces policies for the AI agents used there. A NeMo Relay policy is a Gate policy that tells NeMo Relay which tools to block for a specific AI agent.

Create a policy that names the AI agent and the tools to block. NeMo Relay retrieves published policies from your instance, and then blocks the agent from calling those tools on each device where NeMo Relay runs. A device that's offline when you publish a policy receives it the next time it connects. To end a block, delete the policy, the same way you delete any other policy. See [Delete a policy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-delete-policy.md).

To block a user, a department, a model, or a domain instead, see [Create a Gate policy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-create-explicit-block-policy.md).

## Before you start

Set up NeMo Relay on your users' devices and connect it to your instance. For the steps, see [KB3238571](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238571) in the Now Support Knowledge Base.

NeMo Relay policies are off by default. To turn them on, set the `sn_ai_policy_fwk.nemo_relay.enabled` system property to `true`. Changing the property requires the sn\_ai\_policy\_fwk.admin role. After you turn the property on, the policy form offers the options for blocking an AI agent's tools.

## Important considerations

-   A policy applies to the AI agent, so it blocks the tool for everyone who uses that agent on a device where NeMo Relay runs.
-   The AI agents and tools that you can select come from your AI inventory.
-   A policy blocks a tool by its name, so the tool's name in AI inventory must match the name that the agent uses when it calls the tool.
-   Enforcement activity shows when a policy is sent to NeMo Relay or removed from it, and NeMo Relay logs each blocked tool call on the device.

