---
title: Configuring users and roles
description: Control what each person can see and do in Super Intelligence Control Tower by adding them to the persona user group for their job.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-configuring-users-and-roles.html
release: brazil
topic_type: concept
last_updated: "2026-11-23"
reading_time_minutes: 6
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, personas, user groups, roles, Control Tower admin, AI steward, AI executive]
breadcrumb: [Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Configuring users and roles

Control what each person can see and do in Super Intelligence Control Tower by adding them to the persona user group for their job.

Governing AI across an organization involves several distinct jobs. Platform administrators connect data sources and maintain instance settings. Governance leads author policies, review AI assets through their lifecycle, and respond to risks. Executives follow governance posture and the value of AI investments without changing anything. Control Tower provides a persona for each job, so each person sees the pages and actions their work requires.

Each persona is a user group. Adding a person to a group gives them that persona's access, and removing them takes it away, so you manage access by managing group membership.

To keep access current as people join, change jobs, or leave, Control Tower admins add and remove members on the Users and roles page in Control Tower. Membership changes require the **com.glide.role\_management.provision.enabled** system property to be set to true. The property is false by default, and only a user with the security\_admin role can change it. To choose a group for a person and add them to it, see [Configure users and roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-users-and-roles.md).

## Personas

-   **Control Tower admin**

    Sets up and maintains Control Tower for the organization. A Control Tower admin has the access that the AI steward role grants, plus platform administration, such as user administration, discovery, Veza, and security connections, Multi-instance Management, enforcement point configuration, value controls, and AI risk and compliance settings.

-   **AI steward**

    Leads AI governance. An AI steward authors policies, reviews and approves AI assets through their lifecycle, manages the AI inventory, configures evaluations and value templates, works security findings, and contains AI agents. An AI steward sets up trace connections, and the Control Tower admin sets up discovery, Veza, and security connections.

-   **AI executive**

    Follows governance posture, risk, and the value of AI across the portfolio, with read-only access. An AI executive sees a summary Home page, the AI inventory and asset records, risk and compliance posture, and value dashboards. Pages for configuration and day-to-day governance work are hidden from this persona.

-   **AI product owner**

    Manages the AI assets that they own, through intake, assessment, and lifecycle tasks. An AI product owner keeps the asset records for their AI systems up to date, sees the monitoring data and value dashboards for those systems, and can create value templates and map them to those systems.

-   **AI risk and compliance manager**

    Manages AI risk and compliance, including risk and compliance settings, AI asset assessments, risk and control mapping, compliance evaluations, and findings such as issues, policy exceptions, and AI cases. Membership in this group alone doesn't open Control Tower. To open it, a member also needs to be in one of the other persona groups. For the roles installed with AI Risk and Compliance, see [Roles and responsibilities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/roles-installed-with-ai-risk-and-compliance.md).


## What the AI executive sees

The AI executive persona has read-only access to the pages that summarize governance and value:

-   A Home page with summary cards for the AI inventory, governance posture, regulatory risk, and net AI returns. The recommendation, pending work, and lifecycle task cards are left out.
-   The AI inventory and asset records, with asset actions removed.
-   Risk and compliance posture.
-   The Value, Engagement, and ServiceNow AI dashboards.

Activity Center, Plan, Policies, Security, Monitor, and Settings pages are hidden from the AI executive persona. Security and monitoring metrics appear on the Home page instead.

## How personas grant access

Each persona user group grants one persona role. The persona role contains granular roles, and each granular role opens a specific page or action, such as viewing the AI inventory or changing cost configuration. Because access comes from granular roles, the same page can be read-only for one persona and editable for another.

The Control Tower admin persona role contains the AI steward persona role. A Control Tower admin therefore has the access that the AI steward role grants, and changes to that role carry over to the Control Tower admin persona.

To open Control Tower, a person needs the AI steward, AI product owner, or AI executive persona role, or the admin role. The Control Tower admin persona role qualifies because it contains the AI steward role.

Some user groups also grant roles that their persona role doesn't contain, such as the role that opens the monitoring pages. To give a person a persona, add them to the persona's user group rather than assigning the persona role directly, so that they also get the roles that only the group grants. The following table lists the user group and persona role for each persona.

|Persona|User group|Persona role|
|-------|----------|------------|
|Control Tower admin|Control Tower Admin|sn\_ai\_governance.workspace\_admin|
|AI steward|AI Stewards|sn\_ai\_governance.ai\_steward|
|AI executive|AI Executive|sn\_ai\_governance.aict\_executive|
|AI product owner|AI product owners|sn\_ai\_asset\_mgmt.ai\_asset\_owner|
|AI risk and compliance manager|AI Risk and Compliance Managers|sn\_grc\_ai\_gov.ai\_risk\_and\_compliance\_manager|

For the roles that each persona role contains and the roles that each user group grants, see [Super Intelligence Control Tower roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-roles.md).

A person who belongs to more than one persona group has the combined access of those groups. For example, a person in both the AI Executive group and the AI Stewards group has AI steward access everywhere, including the pages that are hidden from the AI executive persona.

## Example: Setting up personas for an organization

At a financial services company, Maria is the ServiceNow AI Platform administrator and has the admin role. The company is adopting Control Tower to govern its AI systems, and Maria starts by giving one person ownership of the setup.

Maria turns on group membership management and then adds Omar, who runs the company's AI platform, to the Control Tower Admin group. Omar is now a Control Tower admin.

Omar connects the AI platforms that the company uses, so that their AI assets appear in the inventory, and sets up the trace connections that monitoring depends on. He then gives the rest of the organization their personas:

-   He adds Grace and the analysts on her AI governance team to the AI Stewards group. They author the company's AI policies, review new AI assets before deployment, and configure evaluations and value templates. When Grace needs a new discovery connector, she asks Omar, because Control Tower admins set those up.
-   He adds Ben, the chief AI officer, to the AI Executive group. Ben sees a summary Home page, the AI inventory, risk and compliance posture, and the Value dashboards, without the configuration pages that Omar and Grace work in.
-   He adds Sofia, who owns the company's customer service chatbot, to the AI product owners group. Sofia keeps the chatbot's asset record up to date and completes its lifecycle tasks.

Omar gives each person a persona by adding them to its user group, so that each person also gets the roles that only the group grants. When someone joins Grace's team or changes jobs, Omar or Maria changes their group membership, and their access follows.

-   **[Configure users and roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-users-and-roles.md)**  
Add users to or remove users from a persona user group to change the access that they have in Super Intelligence Control Tower.

**Parent Topic:**[Configuring Super Intelligence Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring.md)

