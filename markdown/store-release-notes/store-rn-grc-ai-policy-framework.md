---
title: AI Policy Framework release notes
description: Version history for the ServiceNow AI Policy Framework application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-grc-ai-policy-framework.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 1
breadcrumb: [ServiceNow Store - Governance, Risk, and Compliance version history release notes, ServiceNow Store version history release notes]
---

# AI Policy Framework release notes

Version history for the ServiceNow® AI Policy Framework application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 3.0.7 - December 2026**
    -   New:
        -   AI Passport revocation and reinstatement. Policies can now revoke and reinstate an agent's AI Passport, giving you control at both the agent and the passport level. A built-in AI Passport connector handles this. It is installed by default and records each outcome in the policy audit.
        -   NeMo Relay policy support. You can author policies that govern tool use for NeMo Relay. NeMo Relay retrieves and enforces the policies.- Policy Configuration Admin role. The new Policy Configuration Admin role creates, edits, and deletes connector instances and configures enforcement points. The role is included in the Control Tower admin role. AI stewards no longer configure enforcement points unless they are granted this role.
        -   Private Stack Pro support. Policy enforcement now runs on Private Stack Pro, so you can use it in self-hosted Kubernetes and on-premises environments.
        -   Threat response without deactivation. Threat response policies can create tickets or send notifications without deactivating the agent.
    -   Changed:
        -   Containment status. Using the kill switch now updates the asset's Containment status to match the agent's lifecycle state.
        -   Policy processing. Policy triggering and action processing are more reliable and faster.
    -   Fixed:
        -   Block and unblock now work for new Azure AI Foundry agents.
        -   Block and unblock for AWS AgentCore agents now report the correct result.
        -   Threat response policies that apply to every detection category now match correctly, and tickets they create default to the Security task type.
-   **Version 2.0.12 - November 2026**

    New MVP release of AI Control Tower's Policy Framework and kill switch.

-   **Version 2.0.7 - October 2026**

    New MVP release of AI Control Tower's Policy Framework and kill switch.

-   **Version 1.0.4 - September 2026**

    This is the policy layer that governs what AI assets are allowed to do — covering policy authoring, distribution across enforcement points, decisioning at central and local decision points, enforcement actions from explicit block to kill switch, and immutable audit of every decision. Policies are authored once centrally and enforced at every connected enforcement point. Policies include access control for humans and agents, kill switch, and others.


**Parent Topic:**[ServiceNow Store - Governance, Risk, and Compliance version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-grc.md)

