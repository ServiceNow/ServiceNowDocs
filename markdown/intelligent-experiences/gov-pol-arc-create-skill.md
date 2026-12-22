---
title: Create a skill for an Arc policy
description: Install a published ServiceNow Arc skill for the users a policy covers, or offer it in Discover for them to install.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/gov-pol-arc-create-skill.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 2
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, arc skills, enforced skill, discover, arc policies]
breadcrumb: [Working with Arc policy rules, Managing Arc policies, Controlling AI asset usage, Govern AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Create a skill for an Arc policy

Install a published ServiceNow Arc skill for the users a policy covers, or offer it in Discover for them to install.

## Before you begin

Role required: sn\_ai\_governance.ai\_steward and sn\_app\_arc.admin

The skill must exist and have a published version. For details, see [Publish a skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/publish-skill-arc.md).

## About this task

A skill you add to a policy is available to every user the policy covers. An enforced skill is installed for those users automatically. A skill that isn't enforced is offered in Discover, and each user decides whether to install it.

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Govern** &gt; **Policies** &gt; **Arc policies**.

2.  Select the policy you want to update.

3.  Select **More**.

4.  Select **Skills**.

5.  Select **Create skills**.

    If the policy already has skills, select **+ Add rule** instead.

6.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |**Policy**|Policy that publishes the skill.|
    |**Skill**|Skill to add to the policy.|
    |**Enforced**|Option to install the skill automatically for every user the policy covers. The agent then uses the skill on its own when a task matches, and users can't uninstall or edit it. Cleared by default, so the skill is offered in Discover instead.|
    |**Active**|Option to make the skill available. Selected by default. When you clear it, Arc removes the skill for the users this policy covers.|

7.  Select **Create**.


## Result

The skill appears on the policy's **Skills** tab, and becomes available to the users the policy covers at their next policy sync.

## Example: Install a team skill for everyone on the team

Your support engineers all follow the same steps for triaging escalations, and your team has published those steps as a skill. On a policy whose user criteria cover the support engineering group, create a skill with the following values:

-   **Skill**: the escalation triage skill
-   **Enforced**: Selected

Because the skill is enforced, every support engineer has it after their next policy sync, with nothing to install.

## What to do next

To remove a skill for these users, clear its **Active** option, or remove it from the policy. Removing it doesn't delete the skill itself. For details, see [Remove a rule from an Arc policy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-remove-arc-policy-rule.md).

