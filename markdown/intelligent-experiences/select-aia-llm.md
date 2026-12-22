---
title: Select the LLM for AI agents and agentic workflows
description: Choose the large language model \(LLM\) service provider for agentic AI in AI Admin Hub.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/select-aia-llm.html
release: australia
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 1
keywords: [global LLM, AI agent LLM, use case LLM, agentic workflow LLM, GPT-4, GPT-4o, GPT4, GPT4o]
breadcrumb: [AI Agent Studio settings, Configure AI Agent Studio, AI Agent Studio, Enable AI experiences]
---

# Select the LLM for AI agents and agentic workflows

Choose the large language model \(LLM\) service provider for agentic AI in AI Admin Hub.

## Before you begin

Role required: sn\_aia.admin

## About this task

LLMs are part of the foundation of agentic AI. Different LLMs can provide slightly different performance and responses, so changing the default provider can adjust the response quality of your agentic workflows.

**Note:**

You can change the LLM provider for AI agents without changing the LLM provider for all generative AI skills. Outside of AI Skill Kit, skills attached to AI agents use whichever provider is set as default for the AI agents skill group.

Depending on your region, you may have to consent to using a different service provider.

## Procedure

1.  Navigate to **All** &gt; **AI Admin Hub**.

2.  Select the **Settings** tab.

3.  Under **Manage AI models**, select **Manage model providers**.

4.  Select **Edit model provider**.

    \[Omitted image "edit-model-provider.png"\] Alt text: Manage model provider tab in AI Admin Hub with the edit model provider button highlighted

5.  In the **Select edit scope** section, select **Customize**, and then select **Edit provider for skill groups**.

6.  In the **Select skill groups** field, select **AI Agents**.

7.  In the **Choose a default model provider** field, select a provider.

    \[Omitted image "select-llm-aia.png"\] Alt text: AI Admin Hub with the AI agents skill group model provider set

    Check the **Impact overview** to see which, if any, of your installed AI agents won't be affected by the model provider change.

8.  Select **Save**.


## Result

Your chosen LLM is used as the default for all AI agents and agentic workflows.

## What to do next

Manually test the execution of your agentic AI asset to verify that it behaves as expected. See [Manually test an agentic AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/test-ai-asset-new.md) for instructions for testing your asset in AI Agent Studio.

Also, consider evaluating your asset with its test scenarios to discover trends and opportunities for optimization with the new provider selected. See [Evaluate an agentic AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/launch-aia-eval.md) for instructions for evaluation.

