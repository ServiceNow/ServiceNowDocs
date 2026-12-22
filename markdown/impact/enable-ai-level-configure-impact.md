---
title: Enable AI in Configure Impact
description: Turn on the AI assistant, prepare the data that AI relies on, and set guardrails for AI usage in Impact.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/impact/enable-ai-level-configure-impact.html
release: brazil
topic_type: task
last_updated: "2026-12-11"
reading_time_minutes: 2
keywords: [Configure Impact, Enable AI, Otto panel, AI Guardian, Knowledge Graph]
breadcrumb: [Configure Impact, Configuring Impact, Impact]
---

# Enable AI in Configure Impact

Turn on the AI assistant, prepare the data that AI relies on, and set guardrails for AI usage in Impact.

## Before you begin

Role required: admin

## About this task

The **Configuration Summary** displays the **Enable AI** group of configuration items for the following settings:

-   Enable ServiceNow Otto panel
-   Knowledge Graph
-   Knowledge Center AI readiness
-   Model providers
-   Set up AI Guardian

**Note:**

-   Check your entitlements to determine whether you have access to the **Enable AI** group of configuration items.
-   AI output may be inaccurate and human review of the output is advised.

## Procedure

1.  Turn on the ServiceNow Otto panel toggle switch.

    This toggle switch turns on Otto, the AI assistant in the global header, which gives users access to generative AI skills and AI agents. You can also turn on or turn off web search, response streaming, document uploads, closed chats, and voice input in the **Advanced Features** section.

2.  Review the Knowledge Graph that helps AI interpret the connections in your enterprise data.

    Your default Enterprise Knowledge Graph is created automatically from your instance data and active tables so that AI responses reflect how your data connects. The page lists the tags that mark key tables for answering natural language questions. To add or change tags, select **Manage Knowledge Graph**, which opens the **Knowledge Graph Designer**. In the designer, you can add or edit tags for tables and add synonyms, filters, and exclusions.

3.  Select **Activate** to turn on the Knowledge Center AI readiness features for your knowledge articles.

    These features prepare your knowledge base for AI and include duplicate article detection, knowledge content recommendations in the Otto context menu, and article optimization recommendations.

4.  Review the model providers available for generative AI skills and AI agents.

    The page displays a read-only view of the model providers available for generative AI skills and AI agents, along with the fallback and data routing settings. To manage these settings at the instance level, select the **AI Control Tower** link on the page.

5.  Set up AI Guardian to help protect against prompt injection and offensive content.

    -   Prompt injection protection detects malicious inputs meant to manipulate the model at the instance level. You can log or block them and select the severity level to flag in the report.
    -   Offensiveness protection detects toxic, profane, or sexist language in AI-generated content and is activated separately for a set of Now Assist skills: Creator, AI Control Tower, Schedule generation, Analytics, and custom skills created with Now Assist Skill Kit in the **Available for You** tab.

## Result

On the **Configuration Summary** panel, each item appears selected. The Enable AI card in the Configure Your Product section shows the percentage of configured items in your setup progress. Each configured item appears in the configuration activity list.

**Parent Topic:**[Configure Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/use-impact-setup-hub.md)

**Related topics**  


[Configure Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/use-impact-setup-hub.md)

[Complete the basic setup in Configure Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/basic-setup-in-configure-impact.md)

