---
title: Indicator guide for value templates
description: The indicator guide groups Performance Analytics indicators by their role in the productivity formula. This organization helps you find the correct usage, time, and quality indicators while you build a value template.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/mv-indicator-guide-for-value-templates.html
release: brazil
topic_type: concept
last_updated: "2026-12-07"
reading_time_minutes: 4
keywords: [indicator guide, value template, Performance Analytics indicator, AI system type, AI Control Tower]
breadcrumb: [Value, Explore, Measure AI systems, Measure AI systems, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Indicator guide for value templates

The indicator guide groups Performance Analytics indicators by their role in the productivity formula. This organization helps you find the correct usage, time, and quality indicators while you build a value template.

The indicator guide is a panel in the value template flow that helps you pick the right Performance Analytics \(PA\) indicators for the productivity formula \(Usage × Time × Quality\).

A value template calculates productivity based on usage, time, and quality. You can choose a PA indicator for usage and select an indicator or a constant for time and quality.

With many PA indicators available, locating the right one for value calculation can be challenging. The indicator guide panel next to the Calculation section organizes indicators by formula components, provides descriptions, and enables easy addition to the formula with a single selection.

## When the indicator guide is available

The indicator guide appears when you create a value template or edit a template in the Draft state. After you publish a template, its metric fields can't be edited, so the guide doesn't appear for published or retired templates.

The guide is turned on by default. To show or hide it, use the **Indicator guide** toggle in the Calculation section.

By default, the indicator fields in the Calculation section list only indicators whose names begin with **AIValue**.

## Indicator groups

The guide organizes indicators into tabs. Each tab acts as a filter on the full list of indicators on the instance. The tabs are described in the following table.

|Tab|Indicators shown|
|---|----------------|
|Usage|Indicators that count how often an AI system runs, such as daily skill or agent executions.|
|Time|Indicators that measure the time saved for each run.|
|Quality|Indicators that measure the share of AI outputs that are accepted.|
|Ungrouped|All other indicators, including indicators that haven't been assigned an indicator type yet.|

To find an indicator, enter a term in the **Search** field. You can search by indicator name, description, or category.

## Indicator cards

Each indicator appears as a card that shows the following information and actions:

-   Tags for the indicator type and the AI system types that the indicator applies to, such as Usage and Agentic AI.
-   The indicator name and description. For long descriptions, select **Show more**.
-   An action that adds the indicator to the matching field in the formula, such as **Use as usage indicator** or **Use as quality indicator**.
-   An action that changes the groups of the indicator: **Modify groups** for grouped indicators, or **Add to groups** for ungrouped indicators.

## Filtering by AI system type

A formula built for one type of AI system usually doesn't apply to another. For example, a formula that fits agentic AI typically doesn't fit generative AI, and the same applies to the indicators in the formula.

To narrow the indicators to one type, select an option in the **AI system type** field of the Scope section. The indicator fields in the Calculation section and the indicator guide then show only indicators tagged with that AI system type.

The options in the **AI system type** field depend on the AI systems on your instance, such as agentic AI or generative AI.

The **AI system type** field is optional. Leave it empty when a template applies to more than one AI system type, such as a template that is valid for both agentic and generative AI systems.

When you select an AI system type, the same type is set in the Mapping step and can't be changed there. Only AI systems of that type can be mapped to the template. If you leave the field empty, you select the AI system type in the Mapping step.

## Ungrouped indicators

Indicators that you create through the Performance Analytics indicator creation flow don't have an indicator type or AI system type. These indicators appear on the Ungrouped tab until you add them to groups. To open the creation flow from the template, select **Create indicator**. For more information see, .

You can add an ungrouped indicator to groups, or change the groups of a grouped indicator, by setting its indicator type and AI system type. Group changes apply to the indicator for all users on the instance.

**Related topics**  


[Create and publish a value template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mv-create-and-publish-a-value-template.md)

[Add an indicator to indicator guide groups](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mv-add-an-indicator-to-indicator-guide-groups.md)

[Modify indicator groups](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mv-modify-indicator-groups.md)

