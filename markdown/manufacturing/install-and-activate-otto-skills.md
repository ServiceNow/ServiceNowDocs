---
title: Install and activate ServiceNow Otto skills
description: Install and activate generative AI skills for Manufacturing Commercial Operations to make them available on record pages and in the ServiceNow Otto panel.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/manufacturing/install-and-activate-otto-skills.html
release: brazil
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 1
breadcrumb: [Configure, Manufacturing Commercial Operations]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Install and activate ServiceNow Otto skills

Install and activate generative AI skills for Manufacturing Commercial Operations to make them available on record pages and in the ServiceNow Otto panel.

## Before you begin

Before you activate a skill, install the MCO application that the skill depends on. Installing the ServiceNow Otto plugins alone doesn't make the skills available. For the application plugin that each skill requires, see [ServiceNow Otto skills for Manufacturing Commercial Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/manufacturing/mco-otto-skills.md).

Role required: admin

## ServiceNow Otto for MCO AI agents

To view a list of all the available agents for ServiceNow Otto for MCO, see .

## Procedure

1.  Follow the general procedure in [Activate an AI skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-a-now-assist-skill.md), and select the **MCO** workflow group.

2.  To activate the following NACM configuration, navigate to **Configuration** &gt; **Action** &gt; **Activate**.

    -   Enhance non conformance description
    -   Quality Case Summarization
    -   Detect Claim Anomaly
3.  To edit a skill's prompt, duplicate the skill and edit the copy in AI Skill Kit. See [Clone and edit a ServiceNow skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/clone-and-edit-servicenow-skill.md).


