---
title: Preview and edit a skill in Arc
description: Preview the instructions of an installed skill, and edit the instructions of your custom skills without leaving ServiceNow Arc.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/edit-custom-skill-arc.html
release: brazil
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 1
keywords: [edit skill, SKILL.md, custom skills, skill preview]
breadcrumb: [Skills in Arc, Use, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Preview and edit a skill in Arc

Preview the instructions of an installed skill, and edit the instructions of your custom skills without leaving ServiceNow Arc.

## Before you begin

Role required: sn\_app\_arc.user

## About this task

You can preview the SKILL.md file of any installed default or custom skill. You can edit it only for a custom skill. You can't preview or edit skills that your organization publishes, or a skill's scripts and other files.

**Important:** Saving replaces the file on your computer. If the file changes while you're editing it, your saved version overwrites that change.

## Procedure

1.  Navigate to **Settings** &gt; **Skills**.

2.  Select the skill.

3.  Under **Files**, choose how to open **SKILL.md**.

    -   To preview the file, select **SKILL.md**. A read only preview opens, including its frontmatter. For a custom skill, select **Edit** in the preview to start editing.
    -   To edit a custom skill right away, select the **Edit SKILL.md** icon next to **SKILL.md**. The icon appears only on skills you created.
4.  Change the skill's instructions.

    Keep the frontmatter, the block between two `---` lines that holds the skill's name and description, at the top of the file. It must include a `name:` line and a `description:` line.

5.  Select **Save**, or press Command+S on macOS or Control+S on Windows.

    To discard your changes, select **Cancel**.

    `Skill saved` appears, and the preview shows your changes. If the frontmatter is missing or incomplete, an error appears and the file isn't saved.


**Parent Topic:**[Skills in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/skills-arc.md)

