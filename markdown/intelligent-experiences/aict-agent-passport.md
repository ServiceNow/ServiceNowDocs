---
title: AI Passport
description: An AI Passport is a signed record that Super Intelligence Control Tower issues for an AI agent. It states who the agent is, what it's built to do, what it relies on, and how risky it is.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/aict-agent-passport.html
release: australia
topic_type: concept
last_updated: "2026-12-22"
reading_time_minutes: 5
keywords: [AI Passport, AI Control Tower, agent attestation, agent identity, passport signature, passport life cycle]
breadcrumb: [Working with AI asset records, Discover and manage AI assets, Super Intelligence Control Tower, Enable AI experiences]
solution_area: Platform
---

# AI Passport

An AI Passport is a signed record that Super Intelligence Control Tower issues for an AI agent. It states who the agent is, what it's built to do, what it relies on, and how risky it is.

When AI agents take on real work across the enterprise, the facts that establish an agent's trustworthiness are often scattered, unsigned, and easy to spoof. These facts include who the agent is, what it was built to do, which tools and model it uses, and what its risk classification is. An AI Passport addresses this by giving each managed AI agent a single, portable, tamper-evident identity that any system can verify before trusting the agent.

Control Tower issues the passport and signs the complete record with an issuer key. Because the record is signed, a consuming system can independently confirm that the passport is authentic and has not been altered before it relies on the agent.

## What a passport contains

Each passport is made of the fields the agent declares and that Control Tower discovers about it, and the signed issuance details. In this release, the fields are grouped into these categories:

An AI Passport covers:

-   **Identity**: The agent's unique identifier, name, owner, and use &amp; purpose.
-   **Model, tools, and prompts**: The model that reasons on the agent's behalf, and every tool and prompt the agent uses.
-   **Risk classification**: The agent's risk level, as calculated in Super Intelligence Control Tower.
-   **Issuance**: Who issued the passport and when, plus the cryptographic signature that makes the record tamper-evident.

The following image shows an active passport in Super Intelligence Control Tower.

\[Omitted image "aict-passport-active.png"\] Alt text: AI Passport page for an active passport, showing the passport version, issued and expiry dates, key details, agent identity, agent ownership, and models, tools, and prompts

## Which agents can have a passport

A passport can be issued only for an AI asset in Control Tower that meets all of these conditions:

-   The asset type is agentic AI.
-   The agent is managed in Control Tower.
-   The agent state is Deployed.
-   The agent status is Approved.
-   The agent has a ServiceNow or external reference ID.
-   The agent has values for the mandatory fields: managed by and risk classification.

If an agent doesn't meet these conditions, no draft is created and the issue action isn't available.

**Important:** For an agent with `Risk classification = Unacceptable`, the passport can't be issued.

## Who can act on a passport

The AI steward \(the `sn_ai_governance.ai_steward` role\) is the only persona who can view drafts, issue passports, and revoke passports.

The AI asset owner \(the `sn_ai_asset_mgmt.ai_asset_owner` role\) can view the passport for an agent. The owner can view the Active passport. The owner can also view a Revoked or Expired passport only when the agent has no Active passport. The owner can't see drafts and can't take any actions on a passport.

## How an AI Passport appears in Super Intelligence Control Tower

Super Intelligence Control Tower creates a draft AI Passport for every eligible agent that doesn't have one yet. You can find the passport in three places on the agent's asset record:

1.  **Header**: The **AI Passport** status field shows the passport's current status. For an agent that hasn't been issued a passport yet, the status is “Ready for review.”
2.  **Key details**: On the **Overview** tab, the **Key details** section has an **AI Passport** field with the passport's status and a **View** link that opens the passport. An Active passport also shows when its validity period ends, for example, "Active until 2027-01-06 10:08:52."
3.  **Actions menu**: While the passport is still a draft, the **Actions** menu includes **Issue passport**. The option doesn't appear when the agent has an Active passport.

\[Omitted image "aict-passport-review-and-issue.png"\] Alt text: Review and issue AI Passport page for a draft passport, showing the Issue passport button, key details, agent identity, agent ownership, and the models, tools, and prompts

## Passport life cycle and statuses

A passport starts as a draft. When the AI steward issues it, the passport is Active. It stays Active until a newer version replaces it, until its validity period ends, or until it's revoked. Then it is set to **Superseded** or **Revoked**. For an agent with a revoked passport, the AI steward can issue a new passport.

|Status|What it means|
|------|-------------|
|Draft|The passport hasn't been issued yet.|
|Active|The passport is Active.|
|Active - Changes detected|The agent record has changed in the predefined fields \(risk classification, tools, models, and prompts\) since the passport was issued.|
|Superseded|A newer version replaced this one.|
|Expired|The validity period of the passport ended and the passport wasn't automatically reissued. See [Automatic passport reissue](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-passport-auto-renewal.md).|
|Revoked|The AI steward or the kill switch revoked the passport. See [How to revoke an AI Passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-revoke-an-agent-passport.md).|

-   **[How to issue a passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-issue-an-agent-passport.md)**  
Issue an AI Passport for an agentic AI asset in Super Intelligence Control Tower so other systems can verify the agent's identity and capabilities before they trust it to act.
-   **[How to revoke an AI Passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-revoke-an-agent-passport.md)**  
Revoke an active AI Passport so that verifying systems deny the agent until a new version is issued.
-   **[Automatic passport reissue](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-passport-auto-renewal.md)**  
A scheduled job reissues AI Passports that are nearing the end of their validity period.
-   **[AI Passport version history](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-passport-version-history.md)**  
Each time an AI Passport is reissued, Super Intelligence Control Tower keeps the earlier version as part of the agent's passport history.
-   **[AI Passport properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-passport-properties.md)**  
System properties control the AI Passport APIs and automatic passport reissue.
-   **[AI Passport APIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-passport-apis.md)**  
A system that verifies an AI agent calls the AI Passport APIs to get the agent's signed passport, the keys that verify it, and its revocation status.
-   **[How AI Passport works: an end-to-end example](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-passport-end-to-end.md)**  
This example follows one AI agent from the moment its passport is issued to the moment a third-party system accepts or rejects its request. It shows what each party does, which APIs the third-party system calls, and what it checks before it trusts the agent.

**Parent Topic:**[Working with AI asset records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-managing-ai-assets.md)

