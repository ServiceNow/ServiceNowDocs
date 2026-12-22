---
title: Configure custom skills and rules for Autonomous Engineer
description: Create and manage custom skills and rules, or instructions to control how Autonomous Engineer behaves during a session. Rules are preloaded into every session automatically. Skills are available on demand when you or the agent invokes them by name.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/ae-configure-custom-skills-rules.html
release: australia
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 2
keywords: [custom skills, custom rules, Autonomous Engineer, configure, instructions]
audience: programmer
breadcrumb: [Configure, Autonomous Engineer, Agentic development on the ServiceNow AI Platform, Building applications]
category: AI-assisted application development
---

# Configure custom skills and rules for Autonomous Engineer

Create and manage custom skills and rules, or instructions to control how Autonomous Engineer behaves during a session. Rules are preloaded into every session automatically. Skills are available on demand when you or the agent invokes them by name.

## Before you begin

Role required: admin

## About this task

For details on the benefits of rules and skills and some examples see [Rules and skills apply best practices consistently in Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-rules-skills.md).

## Procedure

1.  Navigate to **All** &gt; **App Development** &gt; **ServiceNow Studio**.

2.  Select the Chats icon \[Omitted image "ba-sns-otto-nav-icon.png"\] Alt text: in the Navigator panel to open Build Agent.

3.  Select the Settings icon \[Omitted image "ba-settings-icon.png"\] Alt text: in the Build Agent chat panel.

    \[Omitted image "ba-settings-panel-1.png"\] Alt text: Build Agent panel showing greeting message and the Settings button

4.  Select the tab for the type of instruction you're creating.

    -   Select the **Skills** tab to create a custom skill.
    -   Select the **Rules** tab to create a custom rule.
5.  Select the **Create skill** or **Create rule** button.

6.  On the form, fill in the fields.

<table><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the instruction. Maximum 100 characters.

</td></tr><tr><td>

Type

</td><td>

Defines the type of instruction.-   Select **Skill** for on-demand guidance
-   Select **Rule** to apply the instruction automatically to every session


</td></tr><tr><td>

Applies To

</td><td>

Controls which Build Agent or Autonomous Engineer sessions use the instruction.-   Select **Instance** to apply to all sessions on the instance
-   Select **Application** to apply only when the session is in the record's application scope
-   Select **Me** to apply the instruction only to you


</td></tr><tr><td>

Active

</td><td>

Availability of the instruction for use. Selected by default.

</td></tr><tr><td>

Description

</td><td>

Description of what the skill or rule does. Maximum 1,000 characters.

</td></tr><tr><td>

Instructions for Build Agent

</td><td>

Instruction text that Build Agent or Autonomous Engineer follows. Plain text only, maximum 2,000 characters. Writing instructions in clear, structured prose helps the agent interpret the guidance accurately.

</td></tr></tbody>
</table>    \[Omitted image "ba-new-custom-rule.png"\] Alt text: New rule editor form with Name, Type, Applies To, Active, Description, and Instructions for Build Agent fields, alongside the Rules settings panel listing existing custom rules with toggle switches.

7.  Select **Save**.

    The new skill or rule appears in the settings panel list. The panel updates automatically to reflect the change.

8.  Edit an existing instruction by selecting its Open rule record icon.

    Make changes to the instruction, then select **Save**.

    \[Omitted image "ba-instruction-edit.png"\] Alt text: Rules panel showing two rule cards with toggles and edit icons

9.  Enable or disable an instruction by selecting its toggle.

    \[Omitted image "ba-instruction-toggle.png"\] Alt text: Skills tab showing the toggle enabled for the add\_comments skill, highlighted with a purple box.


## What to do next

Active rules get dynamically loaded per turn in a Build Agent or Autonomous Engineer session, so they're available immediately. Active skills are available immediately on demand during a session. You don't need to restart Build Agent or Autonomous Engineer after you turn an instruction on or off.

**Parent Topic:**[Configure Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/configure-autonomous-engineer.md)

