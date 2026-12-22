---
title: Reviewing policy enforcement activities
description: Review policy activities and execution results in Super Intelligence Control Tower.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/gov-pol-reviewing-enforcement-activity.html
release: brazil
topic_type: concept
last_updated: "2026-12-14"
reading_time_minutes: 3
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, Policies, enforcement activity]
breadcrumb: [Controlling AI asset usage, Govern AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Reviewing policy enforcement activities

Review policy activities and execution results in Super Intelligence Control Tower.

## Key benefits

-   Confirm a policy actually reached every point it applied to.
-   Tell a real failure apart from a policy that simply didn't apply anywhere it could.
-   Look up a specific person or asset, without checking policies one at a time.

View policy enforcement as an audit trail in the **Enforcement activity** tab. Each entry represents enforcement against one asset and shows its outcome. When a policy triggered the entry, the entry also shows which policy. A policy that enforces through more than one connector produces a separate entry for each connector.

For AI agent containment specifically, the **Enforcement activity** tab shows all agents that were contained automatically through a Threat Response policy, and those contained manually using kill switch protocol. Those contained manually show Kill Switch Manual Trigger in the **Source** column.

An outcome other than success has a specific meaning, not just pass or fail:

-   **Error** means something actually went wrong at a connector, and the record includes why.
-   **Skipped** means no connector applied to that context, because there was nothing to enforce against, because the connector for that point was never configured, or because the connector doesn't act on what the policy names. For example, a policy that blocks a user from an AI agent is skipped when the agent isn't an Arc agent. If you expected enforcement at a given point and see **Skipped**, confirm that point is configured and active on the **Control enforcement points** tab; otherwise, a real coverage gap can look like a clean run. See [Configuring security connections](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-security-connections.md).
-   **Timeout** means a connector didn't respond within its window.

## Use cases

-   Confirm whether a particular person was blocked from a particular model, and which connector enforced it.
-   Check an entry to determine whether a policy needs to be fixed. An outcome other than success can mean the policy simply didn't apply rather than failed.
-   When a user reports they've lost access, or a security review needs to know whether a specific asset has been affected by any policy, filter the activity by that person or asset.

## When to check the audit tables

The audit tables behind the **Enforcement activity** tab hold the full record of each enforcement run. Each run is recorded with related records for the result at each connector, the subjects the run applied to, and the resources it acted on. Refer to these tables when you need more detail than an entry shows, for example:

-   An entry shows **Error**, **Timeout**, or **Skipped**, and you want to know which connector reported it and why.
-   A run covered several people or assets, and you want to see exactly which subjects and resources it applied to.
-   A policy didn't produce the outcome you expected, and you want to compare the run against the policy version it enforced.

For the tables and their fields, see [Policy enforcement audit tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-enforcement-audit-tables.md).

To create or change a policy, see [Managing policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-managing-policies.md).

