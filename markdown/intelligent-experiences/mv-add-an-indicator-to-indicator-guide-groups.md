---
title: Add an indicator to indicator guide groups
description: Assign an indicator type and an AI system type to a Performance Analytics indicator. This ensures it appears under the right group in the indicator guide and in the filtered indicator lists.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/mv-add-an-indicator-to-indicator-guide-groups.html
release: brazil
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 2
keywords: [indicator guide, indicator groups, value template, AI Control Tower]
breadcrumb: [Value, Configure, Measure AI systems, Measure AI systems, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Add an indicator to indicator guide groups

Assign an indicator type and an AI system type to a Performance Analytics indicator. This ensures it appears under the right group in the indicator guide and in the filtered indicator lists.

## Before you begin

Role required: sn\_ai\_governance.ai\_steward

## About this task

Indicators that you create through the Performance Analytics indicator creation flow have no indicator type, so they appear on the Ungrouped tab of the indicator guide. Add an indicator to groups to sort it under the Usage, Time, or Quality tab and to tag it with the AI system type it applies to. You can also change the groups of an indicator that is already grouped.

Group changes apply to the indicator for all users on the instance. You can change the groups later.

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home**.

2.  Navigate to **Settings** &gt; **Rules and Templates** &gt; **Templates** &gt; **All templates**.

3.  Select **Create template**, or open a template in the Draft state and select **Edit template**.

    The indicator guide isn't available for published or retired templates.

4.  In the Calculation section, if the indicator guide isn't shown, turn on the **Indicator guide** toggle.

5.  Find the indicator on the **Ungrouped** tab, or enter its name, description, or category in the **Search** field.

    \[Omitted image "mv-indicator-guide.png"\] Alt text: New template page at Step 1, showing Template details, Scope, and Calculation sections, with the Indicator guide panel listing ungrouped indicators beside them.

6.  On the indicator card, select **Add to groups**.

    The Add to groups dialog box opens.

    \[Omitted image "mv-add-indicator-group.png"\] Alt text: Add indicator to groups dialog for an ungrouped indicator, with lists for the indicators and AI system type, and Cancel and Add buttons.

7.  From the **Indicator type** list, select **Usage**, **Time**, or **Quality**.

8.  From the **AI system type** list, select the AI system type that the indicator applies to.

9.  Select **Save groups**.


## Result

A confirmation message states that groups are saved for the indicator. The indicator appears on the tab that matches its indicator type, with tags for its indicator type and AI system type. When the **AI system type** field of a template is set, the indicator appears only if its AI system type matches.

**Related topics**  


[Indicator guide for value templates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mv-indicator-guide-for-value-templates.md)

[Modify indicator groups](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mv-modify-indicator-groups.md)

[c_Indicators]

