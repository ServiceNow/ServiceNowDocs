---
title: Add custom parameter to an existing custom category
description: Create and save a custom parameter within a category that supports custom parameters.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/now-assist-for-csm/add-new-custom-parameter-to-an-existing-custom-category.html
release: brazil
product: Now Assist for CSM
classification: now-assist-for-csm
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [Generative AI, generative AI for Customer Service Management, generative AI for customer service agents]
breadcrumb: [Add a parameter to the skill, Activate the automated quality assurance skill, Use Automated Quality Assurance for CSM, ServiceNow Otto for CSM, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add custom parameter to an existing custom category

Create and save a custom parameter within a category that supports custom parameters.

## Before you begin

Role required: admin

## About this task

Use this procedure to add custom parameter to an existing custom category. All fields in the form must be completed before saving.

**Note:** You can't add custom parameters to the base system categories.

## Procedure

1.  In the **Define scoring parameter** step, select **Parameter** to add a new parameter.

2.  In the pop-up window, select **Add parameter to existing category**.

3.  On the form, fill in the fields.

<table><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Category

</td><td>

Select the category to which you want to add the parameter. Only existing base system categories appear in the drop-down list.

</td></tr><tr><td>

Parameter name

</td><td>

Assign a name to your parameter.This field supports 40 or lesser characters only.

</td></tr><tr><td>

Parameter description

</td><td>

Add a description to your parameter in less than 160 characters.

</td></tr><tr><td>

Definition

</td><td>

Define how each case should be evaluated for this parameter. Provide detailed scoring criteria and requirements that the LLM can use as a parompt when it starts scoring.You can include tone check, scoring instructions, root cause analysis, phrases to use in conversations, and any other scoring criteria you want the LLM to consider during evaluation.

In the base system, parameters already come with detailed definitions. To modify a definition or add scoring details copy the definition, create a custom parameter, and then add the definition that fits your business needs.

**Note:** The maximum parameter definition supported in the base system is 4000 characters.

Let's consider an example of how a definition works. Consider two parameters : Resolution confirmation and grammar &amp; tone, each with a 50% weight and a Boolean scale for scoring. An agent closes the case with the following comments

"Case is self-explanatory. No reason to raise the case."

Even though the case is marked **Closed**, the LLM evaluates the agent's closing comments and scores the parameter low because the agent didn't provide a clear resolution and the tone was poor.

</td></tr><tr><td>

Exclusion criteria

</td><td>

Define the criteria that you want to exclude from scoring.

</td></tr><tr><td>

Scale

</td><td>

Assign a scoring scale for your parameter, whether numerical \(1 to 5\) or a Boolean value \(Yes or No\)

</td></tr><tr><td>

Active

</td><td>

Select the check box, if you want the parameter to be active and considered in the scoring criteria.

</td></tr><tr><td>

Weight \(%\)

</td><td>

Assign a weight to the parameter.

</td></tr></tbody>
</table>    The new parameter that is created has the type as **Custom** to differentiate from other parameters that are available with the base skill.

4.  Enter a **Category**.

    Only existing base system categories appear in the drop-down list.

5.  Select **Add**.


## Result

The custom parameter is added to the selected custom category. You get a confirmation message confirming the action.

**Related topics**  


[Add custom parameter to a category](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/now-assist-for-csm/add-new-custom-parameter-to-a-new-category.md)

[Edit a custom parameter](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/now-assist-for-csm/edit-a-custom-parameter.md)

