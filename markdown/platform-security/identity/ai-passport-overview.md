---
title: AI Passport overview
description: An AI Passport is a signed record that Super Intelligence Control Tower issues for an AI agent. It states who the agent is, what it's built to do, what it relies on, and how risky it is.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/platform-security/identity/ai-passport-overview.html
release: australia
product: Identity
classification: identity
topic_type: concept
last_updated: "2026-12-22"
reading_time_minutes: 1
keywords: [AI Passport, agent identity]
breadcrumb: [Identity]
---

# AI Passport overview

An AI Passport is a signed record that Super Intelligence Control Tower issues for an AI agent. It states who the agent is, what it's built to do, what it relies on, and how risky it is.

An AI Passport is a declaration, not a credential. On its own, it grants the agent no access. Downstream systems use the verified facts it records to decide what the agent can do.

An AI Passport covers:

-   **Identity**: The agent's unique identifier, name, owner, and use &amp; purpose.
-   **Model, tools, and prompts**: The model that reasons on the agent's behalf, and every tool and prompt the agent uses.
-   **Risk classification**: The agent's risk level, as calculated in Super Intelligence Control Tower.
-   **Issuance**: Who issued the passport and when, plus the cryptographic signature that makes the record tamper-evident.

**Example**: Super Intelligence Control Tower discovers and manages a reimbursement agent and issues it a passport. The passport lists the agent's identity, every resource it needs \(including tools, models, and its prompts\), and its risk classification. If the agent is compromised, its passport is revoked by an AI steward. Any system that checks the passport sees the revocation and blocks the agent from running. Later, once the agent is cleared, a new version of its passport is issued and the agent can run again.

## Where the AI Passport is in Super Intelligence Control Tower

An AI Passport can be issued for an eligible agent from Super Intelligence Control Tower. You can open the issue AI Passport screen from the **Overview** tab of the AI agent.

A passport moves through the states Draft, Active, Expired, Superseded, and Revoked. Users with the `sn_ai_governance.ai_steward` role decide what to do with each passport.

The following image shows an active passport in Super Intelligence Control Tower.

\[Omitted image "bundle-platai.image.aict-passport-active"\] Alt text: AI Passport page for an active passport, showing the status, issuer, passport version, issued and expiry dates, key details, agent identity, agent ownership, and the models, tools, and prompts

For how to issue, review, and manage an AI Passport, see [AI Passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/aict-agent-passport.md).

**Related topics**  


[AI Passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/aict-agent-passport.md)

[How to issue a passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/aict-issue-an-agent-passport.md)

