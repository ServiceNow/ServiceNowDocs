---
title: Security tasks
description: Address possible security threats, policy violations, and access issues on managed AI assets by acting on the security tasks the system generates for AI stewards and security reviewers in Super Intelligence Control Tower.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/ac-security-tasks.html
release: brazil
topic_type: concept
last_updated: "2026-12-09"
reading_time_minutes: 1
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, security task, AI security, threat detection]
breadcrumb: [Managing tasks and approvals, Address action items, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Security tasks

Address possible security threats, policy violations, and access issues on managed AI assets by acting on the security tasks the system generates for AI stewards and security reviewers in Super Intelligence Control Tower.

A security task is a unit of work that Control Tower generates when it detects a security concern on a managed AI asset. Security tasks route to the AI steward or security reviewer responsible for the affected asset, where they can investigate the concern, take remediation action, and document the resolution. Security tasks give AI governance teams a consistent, traceable way to respond to AI-specific security threats.

## How security tasks are generated

Control Tower generates security tasks from several sources:

-   Threat detection on AI agents, including prompt injection, data exfiltration, and policy bypass attempts.
-   Access and privilege monitoring on AI agents that have unusual or excessive permissions.
-   Output deviation detection on AI agents whose responses depart from expected behavior.
-   Dormant agent detection on AI agents that have not been used for an extended period and may pose a stale-credential risk.

## Where security tasks appear

Security tasks appear in:

-   **Activity Center**

    Security tasks appear on the **Security tasks** sub-tab of the **Team**, **Assigned to you**, and **Unassigned** views, depending on assignment.


