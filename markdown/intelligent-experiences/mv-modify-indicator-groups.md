---
title: Modify indicator groups
description: Change the group or the AI system type of a grouped indicator. This ensures that it appears under the correct groups in the indicator guide and in the filtered indicator lists.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/mv-modify-indicator-groups.html
release: brazil
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 2
keywords: [indicator guide, indicator groups, modify groups, value template, AI Control Tower]
breadcrumb: [Value, Configure, Measure AI systems, Measure AI systems, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Modify indicator groups

Change the group or the AI system type of a grouped indicator. This ensures that it appears under the correct groups in the indicator guide and in the filtered indicator lists.

## Before you begin

Role required: sn\_ai\_governance.ai\_steward

The indicator must already belong to a group. To group an ungrouped indicator, add it to groups instead.

## About this task

Each grouped indicator belongs to a calculation group \(usage, time, or quality\) and to one or more AI system types. Modify the groups of an indicator when it fits a different part of the value calculation formula, or when it applies to other AI system types.

Group changes apply to the indicator for all users on the instance. The indicator then appears under its updated groups in the indicator guide.

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home**.

2.  Navigate to **Settings** &gt; **Rules and Templates** &gt; **Templates** &gt; **All templates**.

3.  Select **Create template**, or open a template in the Draft state and select **Edit template**.

    The indicator guide isn't available for published or retired templates.

4.  In the Calculation section, if the indicator guide isn't shown, turn on the **Indicator guide** toggle.

5.  Find the indicator on the **Usage**, **Time**, or **Quality** tab, or enter its name, description, or category in the **Search** field.

6.  On the indicator card, select **Modify groups**.

    The Modify indicator groups dialog box opens and shows the current groups of the indicator.

    \[Omitted image "mv-modify-indicator-group.png"\] Alt text: Modify indicator groups dialog with Usage selected as the calculation group and Agentic AI as the AI system type, plus Cancel and Modify buttons.

7.  From the **Indicator groups \(by what's calculated\)** list, select **Usage**, **Time**, or **Quality**.

    This group sets the part of the value calculation formula that the indicator provides.

8.  From the **Indicator groups \(by AI system type\)** list, select each AI system type that the indicator applies to.

9.  Select **Modify**.


## Result

A confirmation message states that the groups are saved for the indicator. The indicator appears on the tab that matches its calculation group, with tags for its updated AI system types. When the **AI system type** field of a template is set, the indicator appears when its AI system type matches.

**Related topics**  


[Indicator guide for value templates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mv-indicator-guide-for-value-templates.md)

[Add an indicator to indicator guide groups](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mv-add-an-indicator-to-indicator-guide-groups.md)

