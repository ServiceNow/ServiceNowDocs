---
title: Adjust how indirect discovery updates AI assets
description: Balance how quickly your AI asset inventory reflects changes against the processing load on your instance by adjusting the indirect discovery settings for Super Intelligence Control Tower.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-configure-indirect-discovery.html
release: brazil
topic_type: task
last_updated: "2026-11-17"
reading_time_minutes: 2
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, indirect discovery, system property, large inventory]
breadcrumb: [Discovering AI assets through indirect discovery, Discovering AI assets, Discover and manage AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Adjust how indirect discovery updates AI assets

Balance how quickly your AI asset inventory reflects changes against the processing load on your instance by adjusting the indirect discovery settings for Super Intelligence Control Tower.

## Before you begin

Role required: admin

## About this task

The **sn\_ai\_observe.rediscovery.config** system property holds six comma-separated values that control the schedule and volume of indirect discovery. The defaults suit most instances. Adjust them when changes to your AI systems must appear sooner, when large AI systems take several updates to appear in full, or when your inventory holds more AI systems than the default volume can keep current. For a description of each value, see [Indirect discovery system properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-reference-indirect-discovery-properties.md).

## Procedure

1.  Navigate to **All** &gt; **System Properties** &gt; **All Properties**.

2.  In the **Name** column, search for `sn_ai_observe.rediscovery.config`.

3.  Open the record.

4.  In the **Value** field, change the values that you want to adjust.

    Keep all six values in their original order, separated by commas. Leave the third value at its default.

    |Goal|Value to change|
    |----|---------------|
    |**Reflect changes to AI systems sooner or later**|First value, the minutes between checks for each AI system. Default: 1440 \(one day\). Checking more often increases processing on your instance.|
    |**Run the complete check more or less often**|Second value, the days between complete checks. Default: 30.|
    |**Capture large AI systems in fewer updates**|Fourth value, the maximum number of new components, such as tools, models, prompts, and sub-agents, added for an AI system in each update. Default: 200.|
    |**Keep a large inventory current**|Fifth value, the AI systems requested each hour. Default: 2,000, which suits most instances. For a large inventory, raise this value up to a maximum of 5,000.|
    |**Process the sample traces of a large inventory**|Sixth value, the AI systems processed in each run. Default: 1,000. When you raise the fifth value, raise this value by the same factor, so that requested AI systems are processed before the next request.|

5.  Select **Update**.


## Example

To request up to 4,000 AI systems each hour instead of 2,000, double the fifth value, and double the sixth value from 1,000 to 2,000. The property value becomes `1440,30,7,200,4000,2000`.

Doubling the fifth value increases the run time of the hourly job, which occupies instance processing that other jobs could use. To keep the job from running for most of the hour, set the fifth value no higher than 5,000.

