---
title: Import a skill in Arc
description: Import a skill you built or received from another tool into ServiceNow Arc, so that you can run it without rebuilding it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/import-skill-arc.html
release: brazil
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 2
keywords: [import skill, add skill, SKILL.md, frontmatter, custom skills, slash commands]
breadcrumb: [Skills in Arc, Use, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Import a skill in Arc

Import a skill you built or received from another tool into ServiceNow Arc, so that you can run it without rebuilding it.

## Before you begin

-   You've downloaded the skill from the AI tool, as a folder with a SKILL.md file at its root. The folder can also hold `scripts` and `references` subfolders.
-   The SKILL.md file starts with frontmatter, the block between two `---` lines, and the frontmatter has a `name:` line and a `description:` line.

Role required: sn\_app\_arc.user

## About this task

Arc uses the SKILL.md format, so a skill from another tool that uses the same format imports with its scripts and other files. If you only have plain text instructions, ask Arc to create a skill from them instead. For more information, see [Create a custom skill in ServiceNow Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/create-custom-skill.md).

Arc reads the frontmatter one line at a time. Before you import, check the frontmatter:

-   The file starts with `---`, with no blank line above it.
-   The `name:` and `description:` values each fit on one line. A description written across several lines, such as one that starts with `|` or `>`, imports as just that character.
-   Values don't need quotes. Arc keeps any quotes as part of the value.

If `name:` or `description:` is missing, Arc doesn't import the skill, and it doesn't appear on the **Skills** page.

The folder name is set as the skill's slash command, and the `name:` value is set to the name Arc shows. You can't use the folder names `_shared`, `scripts`, `config`, or `_managed`.

## Procedure

1.  Navigate to **Settings** &gt; **Skills**.

2.  Select **Upload SKILL.md**.

3.  Select the skill's SKILL.md folder, and then select **Open**.

4.  To find the skill, select **Custom** under **Filters** on the **Installed** tab.

5.  If the instructions name tools or connectors that Arc doesn't have, preview SKILL.md and edit it.

    For more information, see [Preview and edit a skill in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/edit-custom-skill-arc.md).


## Result

The skill appears on the **Installed** tab with a **Custom** badge. Imported skills run only when you ask, so Arc doesn't use one on its own. To run the skill, enter `/` and the folder name in a chat, or select the skill's command on its card.

**Parent Topic:**[Skills in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/skills-arc.md)

