---
title: Publish a skill
description: Upload a skill to your ServiceNow instance and link it to a policy, so that ServiceNow Arc installs it for the users the policy covers or offers it for them to install.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/publish-skill-arc.html
release: brazil
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 3
keywords: [publish skill, skill package, skill version, Validate package, Enforced, Policy Skills]
breadcrumb: [Configure, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Publish a skill

Upload a skill to your ServiceNow instance and link it to a policy, so that ServiceNow Arc installs it for the users the policy covers or offers it for them to install.

## Before you begin

The skill must be in one of these forms:

-   A .zip file with SKILL.md at its root, or inside a single top level folder, plus any scripts and other files the skill uses
-   A single SKILL.md file that starts with frontmatter, the block between two `---` lines that holds the skill's name and description

**Tip:** If the skill requires a connector, name it on a `connector:` line in the SKILL.md frontmatter. Users can then find the skill with the connector filter on the Skills page.

Role required: sn\_app\_arc.admin

## About this task

-   You publish a skill in three parts: a skill record, a version that holds the uploaded package, and a link from the skill to an agent policy. The link determines whether Arc installs the skill automatically or offers it on the **Discover** tab.
-   Only a skill's current version is sent to users, and only after it's published. Each version you publish gets the next version number. To change a skill, add a new version.
-   Arc sets how a published skill runs, and ignores the `trigger`, `commands`, and `source` lines in the SKILL.md frontmatter.

## Procedure

1.  Navigate to **All** &gt; **ServiceNow Arc** &gt; **Policies** &gt; **Skills**, and select **New**.

2.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Name of the skill, with up to 64 lowercase letters, numbers, and hyphens. It must start and end with a letter or number. For a skill that runs on request, users enter the name after a slash to run it.|
    |Display Name|Name shown to users.|
    |Description|What the skill does and when to use it. Users and the agent use this to determine when the skill applies.|
    |Active|Option to make the skill available. Selected by default.|
    |Owner|Person responsible for the skill.|

3.  Select **Submit**, and open the skill you created.

4.  On the **Skill Versions** tab, select **New**.

5.  In the **Release Notes** field, describe what this version changes.

6.  Select the **Manage Attachments** icon, select **Choose file**, and attach the skill package.

7.  Select **Submit**, and open the version you created.

    The version gets a number, with **State** set to Draft and **Validation State** set to Pending.

8.  Select **Validate package**.

    To fix a package, remove the attachment, attach a corrected one, and validate again.

    The instance checks the package and fills in the package details, such as the file list, size, and whether the package has scripts. If the package is valid, **Validation State** shows Valid, and the **Publish** button appears. If it isn't, **Validation Message** and **Validation Warnings** say what to fix, such as a package that doesn't contain a SKILL.md file.

9.  Select **Publish**.

    The version's state changes to Published, and the skill's **Current Version** shows its number.

10. Navigate to **All** &gt; **ServiceNow Arc** &gt; **Policies** &gt; **Arc Agent Policies**, and open the policy for the users who should get the skill.

11. On the **Policy Skills** tab, select **New**, and in the **Skill** field, select the skill.

12. Choose how users get the skill.

    -   To install it for everyone the policy applies to, select **Enforced**. The agent uses the skill on its own when a task matches. Users can't uninstall or edit it, and can't run it with a slash command.
    -   To offer it on the **Discover** tab for users to install, leave **Enforced** cleared.
13. Confirm that **Active** is selected, and then select **Submit**.


## Result

Users covered by the policy get the skill the next time Arc syncs their policy. Users can see when that last happened under **Settings** &gt; **Agent Sandbox**, in **Last Policy Sync**. When you publish a new version, Arc updates the skill for them automatically.

**Parent Topic:**[Configuring ServiceNow Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/servicenow-cowork-configuring.md)

