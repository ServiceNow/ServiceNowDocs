---
title: Exploring Super Intelligence Control Tower
description: Learn how Control Tower provides centralized visibility and governance across your organization's AI portfolio, connecting strategic planning, asset discovery, monitoring, compliance, and value measurement in a single workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/aict-exploring.html
release: australia
topic_type: concept
last_updated: "2026-12-02"
reading_time_minutes: 6
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, explore]
breadcrumb: [Super Intelligence Control Tower, Enable AI experiences]
solution_area: Platform
---

# Exploring Super Intelligence Control Tower

Learn how Control Tower provides centralized visibility and governance across your organization's AI portfolio, connecting strategic planning, asset discovery, monitoring, compliance, and value measurement in a single workspace.

## Control Tower overview

As your organization deploys AI systems across business units, from generative AI assistants and agentic workflows to classical machine learning models, the challenge shifts from building AI to governing it. Control Tower addresses this by providing a centralized workspace where cross-functional teams can manage the full AI lifecycle.

-   Maintain a complete, current inventory of AI systems, models, prompts, and tools across ServiceNow and external platforms including AWS, Azure, and Google Cloud.
-   Detect quality and safety regressions before they escalate, using automated scoring and trend analysis for AI interactions in production.
-   Track compliance posture against frameworks like NIST AI RMF and EU AI Act across your AI assets.
-   Quantify the business value of AI investments with productivity, cost savings, and adoption metrics tied to individual AI systems.
-   Coordinate governance work across cross-functional teams with lifecycle playbooks, approval routing, and AI-generated recommendations.

## Control Tower users

|User|Description|
|----|-----------|
|AI steward|Oversees the state of AI across all inventory, including value and adoption insights. Reviews quality and safety scores, monitors risk and compliance posture, investigates cases and inquiries, and coordinates with AI system owners to maintain governance standards.|
|Platform administrator|Activates Control Tower plugins, turns on group membership management, and adds the first Control Tower admin.|
|Control Tower admin|Sets up and maintains Control Tower for the organization, including AI platform and trace connections, Multi-instance Management, enforcement points, users and roles, value controls, and AI risk and compliance settings. Tailors Control Tower pages by configuring the widgets on them, so that each page presents the terminology, level of detail, and records that teams work with. Widget configurations apply to all users on the instance.|
|AI executive|Follows governance posture, risk, and the value of AI across the portfolio with read-only access, from a summary Home page, the AI inventory, risk and compliance posture, and value dashboards.|
|AI product owner / AI asset owner|Manages the AI assets they own, views value and adoption metrics for their systems, tracks lifecycle status, and creates or responds to AI cases and approval requests.|
|Risk and compliance user|Monitors risk classifications, reviews compliance posture against authority documents and policies, manages risk assessments, and helps track regulatory changes affecting AI assets.|

For the access and user group of each persona, see [Configuring users and roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-configuring-users-and-roles.md).

## Control Tower workflow

The following workflow shows how different users work together in Control Tower to take an AI asset from strategic planning through ongoing value measurement.

\[Omitted image "mmasset0022035-managing-ai-assets-with-ai-control-tower-vertical.png"\] Alt text: Infographic showing the Control Tower workflow across six pillars: Plan, Discover, Manage, Govern, Monitor, and Measure. For the text description, refer to the table that follows.

1.  **Plan AI strategy.** Strategic planners and AI stewards define AI priorities, set measurable goals, and track planning items and costs through integrations with Goal Framework, Strategic Planning, and PPM Standard.
2.  **Build the AI asset inventory.** Control Tower admins and AI stewards bring AI assets into the inventory through three discovery and registration mechanisms. Discovery automatically syncs ServiceNow AI assets — including skills, models, prompts, datasets, agents, and tools — into Control Tower. Hyperscaler connections, which Control Tower admins set up, find AI assets across external platforms like AWS Bedrock, Azure AI Foundry, Copilot Studio, and Google Cloud Platform Vertex AI. AI stewards register Model Context Protocol \(MCP\) servers through AI Gateway, where each registration is routed through an approval playbook before the server joins the inventory and benefits from AI Gateway's governance, observability, and security controls.
3.  **Manage assets through the lifecycle.** AI stewards and AI product owners take each asset through lifecycle playbooks — onboard, assess, build and test, and deploy — with the right approvals routed to the right reviewers at each phase. Lifecycle playbooks are how governance, risk, and compliance checks get applied operationally as an asset progresses toward deployment.
4.  **Govern AI assets.** Risk and compliance users classify assets against frameworks like NIST AI RMF and EU AI Act and track regulatory posture across the inventory. AI stewards maintain AI security and privacy controls, including agent identities, access controls, privileged agent reviews, and dormant system reviews. Governance activities continue throughout an asset's lifecycle, not just at onboarding.
5.  **Monitor AI in production.** The evaluation engine scores AI interactions automatically against quality and safety metrics. AI stewards review scores and trends, investigate regressions in low-scoring sessions, and coordinate with AI system owners to remediate issues by adjusting agent configuration, prompts, or tools.
6.  **Measure value and adoption.** AI product owners and AI stewards track value realization — productivity gains, cost savings, and user adoption — across the AI portfolio, then identify optimization opportunities to improve return on AI investments.

## Control Tower benefits

|Benefit|Feature|Users|
|-------|-------|-----|
|Review your AI portfolio at a glance — top priority actions, inventory composition, governance posture, regulatory risk, realized value, and outstanding tasks — from a single landing page.|[Home](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-ai-portfolio-overview.md)|Control Tower admin, AI steward, AI executive, AI product owner|
|Track governance work across your team — your assigned items, team workload, unassigned queue, and AI-generated recommendations — in one workspace.|[Activity Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-activity-center.md)|Control Tower admin, AI steward, AI product owner|
|Focus on the highest-priority governance work automatically surfaced across the product, and resolve routine issues with supervised or unsupervised AI agents.|[Recommendations and AI insights](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-recommendations-ai-insights.md)|Control Tower admin, AI steward, AI product owner|
|View and update every aspect of an AI asset — details, lifecycle phase, risk and compliance posture, security findings, monitoring scores, and realized value — from a single record page.|[Working with AI asset records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/disc-managing-ai-assets.md)|Control Tower admin, AI steward, AI product owner|

## What to explore next

To learn more about each area of Control Tower, see the following topics:

-   [Configuring Super Intelligence Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-configuring.md)
-   [Planning your AI strategy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-planning-ai-strategy.md)
-   [Discovering and managing AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-discovering-ai-assets.md)
-   [Governing AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-governing-ai-assets.md)
-   [Monitoring AI systems](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-monitoring-ai-systems.md)
-   [Measuring AI impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-measuring-ai-impact.md)
-   [Addressing your AI action items](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-addressing-ai-action-items.md)

