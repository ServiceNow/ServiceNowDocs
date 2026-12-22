---
title: Turn on Intelligent approvals
description: Turn on intelligent approvals to automate routine approval requests.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/build-workflows/turn-on-intelligent-approvals.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 1
keywords: [Intelligent approvals activation]
breadcrumb: [Configure, Intelligent approvals, Build workflows]
---

# Turn on Intelligent approvals

Turn on intelligent approvals to automate routine approval requests.

## Before you begin

Role required: sn\_generative\_ai.nsa\_admin or sn\_nowassist\_admin.nsa\_admin. For more information about roles, see [AI Admin Hub roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/roles-installed-with-now-assist-admin.md).

## Procedure

1.  Navigate to **All** &gt; **Admin Center** &gt; **AI Admin Center**.

    \[Omitted image "ai-admin-center-landing-01.png"\] Alt text: AI Admin Center landing page

2.  From the AI Admin Center landing page navigate to **Asset library** &gt; **Skills**.

    \[Omitted image "ai-admin-center-skills-02.png"\] Alt text: List of AI skills

3.  Search for **Intelligent Policy Evaluation**.

    \[Omitted image "ai-admin-center-skills-filtered-03.png"\] Alt text: Filtered list of AI skills

4.  Select the skill **Intelligent Policy Evaluation** to view its details.

    \[Omitted image "ai-admin-center-skill-details-intelligent-policy-eval-04.png"\] Alt text: Intelligent policy evaluation skill details page

5.  Review the prerequisites, which will also be turned on with this skill.

6.  Select **Activate**.

7.  Select **Continue** to verify the activation of prerequisite skills.

    \[Omitted image "ai-admin-center-activate-skill-prereq-05.png"\] Alt text: Verify activation of prerequisite skill

8.  Select **Advanced setup** to configure access and role settings for the skill.

    \[Omitted image "ai-admin-center-skill-advanced-setup-06.png"\] Alt text: Advanced setup option

9.  Define the skill access options.

    \[Omitted image "ai-admin-center-set-skill-access-07.png"\] Alt text: Default skill access options

    By default, this skill requires users have the **sn\_iap.policy\_reader** role.

10. Select **Activate**.

    \[Omitted image "ai-admin-center-skill-active-08.png"\] Alt text:


## Result

\[Omitted image "ai-admin-center-skill-list-active-09.png"\] Alt text: Intelligent policy evaluation skill is active

You can automate routine approvals by having AI make approval decisions based on your existing policy documents.

## What to do next

Activate the Intelligent approvals activation agent. For details, see [Activate Intelligent approvals activation agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/activate-intelligent-approvals-activation-agent.md).

