---
title: Exploring policies
description: Learn how policies let you automatically respond to detected AI threats, block AI usage outright, or control what Arc can do on your users' devices, and where policies are enforced across Super Intelligence Control Tower.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/gov-pol-exploring.html
release: australia
topic_type: concept
last_updated: "2026-11-30"
reading_time_minutes: 5
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, explore]
breadcrumb: [Controlling AI asset usage, Govern AI assets, Super Intelligence Control Tower, Enable AI experiences]
solution_area: Platform
---

# Exploring policies

Learn how policies let you automatically respond to detected AI threats, block AI usage outright, or control what Arc can do on your users' devices, and where policies are enforced across Super Intelligence Control Tower.

## Policies overview

Blocking a rogue AI agent or containing a detected threat typically involves writing custom scripts, or reacting to an issue that's often discovered well after it has occurred. These approaches don't scale past a handful of one-off exceptions, and they don't hold up consistently across every platform your organization runs AI on.

Policies address this by letting you define that governance once, as a reusable rule, instead of reacting case by case.

-   Respond automatically when a detected threat, such as a prompt injection or excessive data exposure, crosses a threshold you define.
-   Stop a specific AI agent, model, domain, or tool from being used, without writing a flow.
-   Control which tools, network destinations, and files Arc can use, and which of its actions wait for a person's approval.
-   Preview which requests a policy would affect before publishing it.
-   See exactly which policy blocked or allowed a given request, and why.

## Policy users

|User|Description|
|----|-----------|
|Control Tower admin|Configures the control enforcement points where policies are enforced.|
|AI steward|Creates, edits, clones, and deletes Threat Response and Gate policies, and reviews policy enforcement activity to confirm policies are working as expected.|
|AI steward with the sn\_app\_arc.admin role|Creates, edits, and deletes Arc policies and the rules in them.|

## Policy types

Each policy type suits a different governance need.

-   **Threat Response**

    Watches for a specific threat category, such as sensitive data disclosure or prompt injection, crossing a threshold you define \(for example, more than 50 detections in 10 minutes\). When triggered, deactivates the affected agent, and can create a ticket for a team or notify a group. The affected agent stays offline until it's reinstated. For details, see [Threat Response policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-threat-response.md).

-   **Gate**

    Stops a user or a department from using a specific AI agent, model, or domain, or stops an AI agent from using specific tools. Once initiated, the block stays in effect until the policy is deleted. For details, see [Gate policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-explicit-block.md).

-   **Arc**

    Shapes what ServiceNow Arc can do on users' devices, such as which tools it can call, which hosts it can reach, and which actions wait for approval. Each policy layers over the default Arc policy for the users it covers. For details, see [Arc policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-arc-policies.md).


## Policy enforcement points

Policies are evaluated and enforced at points throughout your organization.

-   **Arc**

    Blocks and unblocks a person's access to ServiceNow Arc agents. Arc becomes an enforcement point when ServiceNow Arc is installed on your instance.

-   **Agent Client Collector \(ACC\)**

    Blocks and unblocks AI agents by model or domain, through ACC's AI governance policy.

-   **Cloud-hosted agent platforms**

    Amazon Bedrock, Amazon Bedrock AgentCore, Azure AI Foundry, and Gemini Enterprise Agent Platform agents. Each platform is enforced through its own native access control, so the same rule reaches an agent no matter which of these it runs on.

-   **Okta**

    Blocks and unblocks a person's access through their Okta-managed identity.

-   **NVIDIA NeMo Relay**

    Blocks and unblocks the tools that an AI agent can call, on users' devices where NeMo Relay runs. For details, see [Managing NeMo Relay policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-managing-nemo-relay-policies.md).

-   **ServiceNow agents**

    Blocks and unblocks AI agents hosted by ServiceNow.


For a complete list, see [Control enforcement points](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-enforcement-points.md).

## Policies workflow

This infographic shows a sample end-to-end workflow in which the Control Tower admin sets up policy enforcement points, and the AI steward creates policies and reviews enforcement activity.

\[Omitted image "mmasset0022400-policies-workflow-ai-control-tower-vertical.svg"\] Alt text: Infographic showing policy enforcement configuration and actions taken by the AI steward. For details, refer to the following description.

In this workflow:

1.  The Control Tower admin configures one or more control enforcement points.
2.  The AI steward creates a Threat Response policy and defines the threat category, its scope, and the threshold that triggers a response.
3.  The AI steward creates a Gate policy and defines who is blocked and what they're blocked from using.
4.  Once published, the policy is enforced at whichever connected points apply.
5.  The AI steward reviews enforcement activity to confirm the policy is working as expected.

## Policies benefits

|Benefit|Feature|Users|
|-------|-------|-----|
|Respond automatically to a detected threat before it spreads further.|[Create a Threat Response policy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-create-threat-response-policy.md)|AI steward|
|Stop specific AI usage outright, without writing a flow.|[Create a Gate policy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-create-explicit-block-policy.md)|AI steward|
|Stop an AI agent from calling specific tools.|[Create a NeMo Relay policy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-create-nemo-relay-gate-policy.md)|AI steward|
|Give specific groups different Arc behavior, without changing the default for everyone.|[Managing ServiceNow Arc policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-managing-arc-policies.md)|AI steward with the sn\_app\_arc.admin role|
|Confirm a policy is working as expected.|[Reviewing policy enforcement activities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-reviewing-enforcement-activity.md)|AI steward|

## What to explore next

To learn more about configuring and using Policies, see:

-   [Configuring policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-configuring.md)
-   [Managing policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-managing-policies.md)
-   [Managing NeMo Relay policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-managing-nemo-relay-policies.md)
-   [Managing ServiceNow Arc policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-managing-arc-policies.md)
-   [Reviewing policy enforcement activities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-reviewing-enforcement-activity.md)
-   [Policies reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/gov-pol-reference.md)

