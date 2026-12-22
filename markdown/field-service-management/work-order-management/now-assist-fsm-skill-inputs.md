---
title: Skill inputs for ServiceNow Otto for Field Service Management \(FSM\)
description: Use the inputs for each skill to configure how a skill is used.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/work-order-management/now-assist-fsm-skill-inputs.html
release: brazil
product: Work Order Management
classification: work-order-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure ServiceNow Otto for Field Service Management \(FSM\), Set up work orders and tasks, Configure, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Skill inputs for ServiceNow Otto for Field Service Management \(FSM\)

Use the inputs for each skill to configure how a skill is used.

## Skills Overview

Depending on the selected skill, you can configure inputs. These settings determine how a skill is used. An input identifies the data that is used for a skill, such as the table and fields used to generate a work order task summary.

You can use Now LLM Service, Azure OpenAI, Google Gemini or Anthropic Claude as the AI model provider for all generative AI skills and AI agents. Use the Configuration Controls in [Super Intelligence Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-landing.md) to define which options are available, then set the skill-level preferences in the [AI Admin Hub console](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/manage-large-language-models.md). For more information, see [Large language models on the ServiceNow AI Platform](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/exploring-large-language-models.md).

## Work order task summarization skill

The work order task summarization skill includes the inputs that identify the table and fields that are used when a closure note summary is generated.

The following table lists the inputs for the work order task summarization skill.

<table id="table_case_summary_inputs"><thead><tr><th>

Input

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Input table

</td><td>

Work Order Task \[wm\_task\]

</td></tr><tr><td>

Input fields

</td><td>

-   Description
-   Short description
-   Work notes
-   Additional comments
-   Affected Product name
-   Part requirement model
-   Part requirement required quantity
-   Part requirement reserved quantity

</td></tr></tbody>
</table>## KB generation skill

The KB generation skill includes the inputs that identify the table and fields that are used when the knowledge article draft is generated for a case.

The following table lists the inputs for the knowledge article generation skill.

<table id="table_mnf_45q_1bc"><thead><tr><th>

Input

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Input table

</td><td>

Work Order Task \[wm\_task\]

</td></tr><tr><td>

Input fields

</td><td>

-   Short description
-   Description
-   Work notes
-   Comments

</td></tr></tbody>
</table>