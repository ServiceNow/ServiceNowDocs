---
title: Create and publish a value template
description: A value template defines the formula used to calculate productivity gains for mapped AI systems. After you publish a template, the value job runs automatically and populates the Value dashboard.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/mv-create-and-publish-a-value-template.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 6
keywords: [create value template, publish value template, Control Tower]
breadcrumb: [Value, Configure, Measure AI systems, Measure AI systems, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Create and publish a value template

A value template defines the formula used to calculate productivity gains for mapped AI systems. After you publish a template, the value job runs automatically and populates the Value dashboard.

## Before you begin

Role required: sn\_ai\_governance.ai\_steward

## About this task

Create a value template when you want to measure the productivity value of one or more AI systems. You define the metric once, map the AI systems that the metric applies to, test the calculation, and then publish the template.

The template flow includes three stages: Formula, Mapping, and Test \(optional\). All fields remain editable until you publish the template.

While you set up the formula, you can use the indicator guide to find the usage, time, and quality indicators that fit your template. The guide is available until you publish the template.

Productivity is calculated as: Usage × Time × Quality. Where Usage is how often an asset is used, Time is how much time it saves per use, and Quality is the share of outputs that are accepted.

A template saved as a draft is listed in the Draft state and does not calculate value until you publish it.

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home**.

2.  Navigate to **Settings** &gt; **Rules and Templates** &gt; **Templates** &gt; **All templates**.

    \[Omitted image "mv-create-and-publish-a-value-template.png"\] Alt text: Rules and templates page with the All templates tab open, listing published OOB templates by template type, persona, state, and description, with the Create template button.

3.  Select **Create template**.

    \[Omitted image "mv-create-and-publish-template-formula.png"\] Alt text: &lt;alt&gt;New template page at Step 1 with Agentic AI scope, a selected usage indicator, time and quality constants, Formula preview, and the Indicator guide Usage tab.&lt;/alt&gt;

4.  Enter a name, a department, and a description for the template.

    The template detail fields are described in the following table.

    |Field|Description|
    |-----|-----------|
    |**Template name**|Enter a unique name for the template. This field is required.|
    |**Value template category**|Select the category, such as **Productivity**. The Productivity category measures total productivity gain in terms of time saved.|
    |**Department**|Select the department that the template applies to.|
    |**Description**|Enter a description of the template.|

5.  In the Scope section, select the persona that the AI system supports, such as Agent, in the **Persona** field.

6.  In the **AI system type** field, select the type of AI system that the template applies to, such as Agentic AI or Generative AI.

    The indicator fields and the indicator guide show only the indicators tagged with the selected AI system type.

    The selected type is also set in the Mapping step and can't be changed there, so only AI systems of this type can be mapped.

    Leave this field empty if the template applies to more than one AI system type.

    The available options depend on the AI systems on your instance.

7.  Use the indicator guide to find the indicators for the formula.

    The indicator guide appears beside the Calculation section. To show or hide it, use the **Indicator guide** toggle.

    Browse the **Usage**, **Time**, **Quality**, and **Ungrouped** tabs, or search by indicator name, description, or category.

    To add an indicator to the formula, select the action on its card, such as **Use as usage indicator**. The indicator is selected in the matching field.

    If no indicator fits, select **Create indicator** to create a Performance Analytics indicator. New indicators appear on the Ungrouped tab until you add them to groups.

8.  In the **Usage indicator** field, select the indicator that measures execution, such as agent execution, use case execution, skill execution, worker execution, or third-party system execution.

    By default, the list shows only indicators whose names begin with AIValue.

9.  From the **Time value type** list, select an option.

    -   To derive time saved from usage, select **Indicator**, and then select an indicator in the **Time indicator** field.
    -   To apply a fixed baseline, select **Constant**, and then enter the time saved per use in the **Time constant \(in minutes\)** field.
10. From the **Quality type** list, select an option.

    -   To use an indicator, select **Indicator**, and then select an indicator in the **Quality indicator** field.
    -   To use a fixed value, select **Constant**, and then enter the share of accepted outputs in the **Quality constant \(in %\)** field. The value defaults to 50 percent, which you can overwrite.

        **Note:** If observability isn't available on your instance, for example in regulated markets, the Quality score option doesn't appear in the Quality type list. Select Constant and enter a value in the Quality constant \(in %\) field.

    **Note:**

    Productivity = Usage × Time × Quality. Productivity is calculated by multiplying how often an asset is used, how much time it saves per use, and the share of outputs that are accepted.

    After you select the indicators, the Formula preview shows the selected usage, time, and quality values.

    The scope and calculation fields are described in the following table.

    |Field|Description|
    |-----|-----------|
    |Persona|Select the persona that the metric applies to. This field is required.|
    |AI system type|Select the type of AI system that the template applies to. The selection filters the indicators and the AI systems that you can map. This field is optional.|
    |Usage indicator|Select the usage indicator for the calculation. This field is required.|
    |Time value type|Select how the time value is provided, such as constant or an indicator.|
    |Time indicator|Select the indicator that provides the time saved per use. This field is required when the time value type is Indicator.|
    |Time constant \(in minutes\)|Enter the time saved per use, in minutes. This field is required when the time value type is constant.|
    |Quality type|Select how the quality \(acceptance\) value is provided, such as constant or an indicator.|
    |Quality indicator|Select the indicator that provides the share of accepted outputs. This field is required when the quality type is Indicator.|
    |Quality constant \(in %\)|Enter the share of outputs that are accepted, as a percentage. This field is required when the quality type is Constant.|

    To include additional metrics in the calculation, select **Add metrics**.

11. Select **Save as draft**.

12. Select **Next** to map the AI systems that the metric applies to.

    \[Omitted image "mv-create-and-publish-template-map.png"\] Alt text: Step 2: Mapping page for the ITSM Incident Agents – Productivity template, with Agentic AI selected and one incident agent chosen, ready to map using Map AI systems.

13. Select the AI systems to map in the **AI system** field.

    If you selected an AI system type in the Formula step, that type is already set and can't be changed. Otherwise, select an option in the **AI system type** field first.

14. Select **Map AI systems**.

    You can select more than one AI system. Your selections are saved automatically.

15. Select **Next**.

16. Select the AI systems to test, and then select **Validate and calculate**.

    \[Omitted image "mv-create-and-publish-template-test.png"\] Alt text: Test step of a draft value template, showing the formula, data collection frequency, an instance selector, and one mapped Agentic AI system ready for validation.

    You can select up to 10 AI systems at a time. The value job runs and shows the numbers under current productivity or new productivity, depending on whether the AI system already has a template.

17. Select **Publish template**.

    If a selected AI system already has a published template, a message states that the existing mapping is retired when you publish. Confirm the override to continue.


## Result

The template is published and mapped to the selected AI systems. The value job calculates the productivity gains for the previous day and shows them on the Value dashboard.

The template is listed on the **Templates** tab. A template saved with **Save as draft** is listed in the Draft state and does not calculate value until you publish it.

**Related topics**  


[Indicator guide for value templates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mv-indicator-guide-for-value-templates.md)

