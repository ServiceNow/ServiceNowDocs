---
title: Add a value template
description: Add a value template to define, calculate, and track the value delivered by an AI asset.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/ai-control-tower/create-value-template.html
release: brazil
product: AI Control Tower
classification: ai-control-tower
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Using value templates, Using \(legacy\), Super Intelligence Control Tower \(legacy\), Establishing AI governance, Enable AI Experiences]
---

# Add a value template

Add a value template to define, calculate, and track the value delivered by an AI asset.

## Before you begin

Role required: \[sn\_ai\_governance\_ai\_steward\]

## Procedure

1.  Navigate to **Workspaces** &gt; **Super Intelligence Control Tower \(Legacy\)**.

2.  Select the **AI asset inventory** tab and navigate to the asset that you want to assign a value template to.

3.  In the **Value template** tab, select **Add template**.

    \[Omitted image "aict-add-value-template.png"\] Alt text: Value template tab.

4.  On the Add value template form, fill in the fields.

    For a description of the field values, see [Add value template form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-control-tower/add-value-template-form.md).

5.  Select **Save as draft**.

6.  Validate and test the formula against the available dataset by selecting **Validate and calculate output**.

    You can change the values and validate the formula until you’re satisfied with the output.

7.  If you’re satisfied with the output, publish the template by selecting **Publish**.

    When a value template is published, it’s modified across all instances and subsequent calculations are based on the new template.


