---
title: Model provider updates
description: Review these updates to learn which model providers and models are available for your skills and agents. Review the model cards for information about how each model is intended to be used.Review the models added, retired, and made available in the November 2026 release.Review the models added, retired, and made available in the October 2026 release.Review the models added, retired, and made available in the September 2026 release.Review the models added, retired, and made available in the August 2026 release.Review the models added, retired, and made available in the July 2026 release.Review the models added, retired, and made available in the June 2026 release.Review the Now LLM Service model improvements released in May 2025.Review the Now LLM Service model improvements released in March 2025.Review the Now LLM Service improvements released in November 2024.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/servicenow-large-language-model-now-llm/now-llm-model-updates.html
release: australia
product: ServiceNow Large Language Model \(Now LLM\)
classification: servicenow-large-language-model-now-llm
topic_type: concept
last_updated: "2026-12-01"
reading_time_minutes: 24
keywords: [model card, Now LLM Service, LLM, Large language model, Generative AI, Gen AI, Now Assist, model card, Now LLM Service, LLM, Generative AI, Now Assist, model card, Now LLM Service, LLM, Generative AI, Now Assist, model card, Now LLM Service, LLM, Generative AI, Now Assist, model card, Now LLM Service, LLM, Generative AI, Now Assist, model card, Now LLM Service, LLM, Generative AI, Now Assist, model card, Now LLM Service, LLM, Generative AI, Now Assist, model card, Now LLM Service, LLM, Generative AI, Now Assist, model card, Now LLM Service, LLM, Generative AI, Now Assist, model card, Now LLM Service, LLM, Generative AI, Now Assist]
breadcrumb: [Large language models on the ServiceNow AI Platform, Enable AI experiences]
---

# Model provider updates

Review these updates to learn which model providers and models are available for your skills and agents. Review the model cards for information about how each model is intended to be used.

## Model cards

Large language models \(LLMs\) are complex machine-learning models that are trained on large datasets like websites and documentation to perform language-related tasks. Examples include text generation for case summaries and resolution notes.

Model cards explain the specific model's context, intended use, training data, limitations, and other important information.

These model cards reflect the AI models that power various features within the ServiceNow platform. These include skills, agents, and agentic workflows within ServiceNow Otto as well as AI powered features outside of ServiceNow Otto. To see which model a ServiceNow Otto skill, agent, or agentic workflow is using, you can check the skill list in the AI Admin Hub console and review the LLM service column.

**Note:** For information about how customer data is handled by these models, including data retention and restrictions on using customer data for training, see the [Instance Security Best Practices Guide](https://www.servicenow.com/content/dam/servicenow-assets/public/en-us/doc-type/resource-center/white-paper/instance-security-best-practice.pdf).

-   **[Model card for Gemma 4 26B A4B](https://downloads.docs.servicenow.com/resource/enus/infocard/20261110-SN-Gemma-4-model-card.pdf)**

    Selectable ServiceNow Otto model for enterprise AI that enhances text-based automation and content generation in ServiceNow workflows, including requester OOTB skills, custom skills, and agentic use cases.

    This model is available for Generative AI Controller application 15.1 or higher.

-   **[Model card for ServiceNow large language model \(V2\)](https://downloads.docs.servicenow.com/resource/enus/infocard/sn-llm-v2.pdf)**

    ServiceNow Otto model for enterprise AI that enhances text-based automation and content generation in ServiceNow workflows, including requester OOTB skills, custom skills, and agentic use cases.

    This model is available for Generative AI Controller application 11.2 or higher.

-   **[Model card for ServiceNow small language model \(V2\)](https://downloads.docs.servicenow.com/resource/enus/infocard/sn-slm-v2.pdf)**

    ServiceNow Otto model for enterprise AI that enhances text-based automation and content generation in ServiceNow workflows, including creator and fulfiller OOTB skills as well as custom skills.

    This model is available for Generative AI Controller application 11.2 or higher.

-   **[Model card for ServiceNow third party large language model](https://downloads.docs.servicenow.com/resource/enus/infocard/third-party-llm.pdf)**

    ServiceNow Otto models used for AI-driven solutions for text generation, summarization, and conversational AI.

-   **[Model card for ServiceNow Voice AI Speech-to-Text and Text-to-Speech models](https://downloads.docs.servicenow.com/resource/enus/infocard/sn-voice.pdf)**

    Models used within ServiceNow AI Voice Agents for converting spoken user input to text and generating natural-sounding speech from AI responses.

-   **[Model card for ServiceNow AI Guardian model](https://downloads.docs.servicenow.com/resource/enus/infocard/sn-na-guardian.pdf)**

    This model provides content moderation and helps identify different kinds of prompt injection attacks and offensive content.

-   **[Model card for ServiceNow Inferred CSAT and Factors large language model](https://downloads.docs.servicenow.com/resource/enus/infocard/csat-llm.pdf)**

    This model is designed to ingest a conversation and predict a CSAT score as well as factors that explain the predicted score.


**Parent Topic:**[Large language models on the ServiceNow AI Platform](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/servicenow-large-language-model-now-llm/exploring-large-language-models.md)

## November 2026

Review the models added, retired, and made available in the November 2026 release.

The November release adds restricted models from Azure OpenAI, AWS Claude, and Google Gemini, and retires Claude Sonnet 4.5. Restricted models support specific features only. You can't select them for your skills and agents.

### Default models

A default model is the model within each provider where traffic is automatically directed by default for all supported skills and agents.

-   Azure OpenAI: GPT-5.4
-   AWS Claude: Claude Sonnet 4.6
-   Google Gemini: Gemini 3.5 Flash

### New models

Restricted models that are new in this release are GPT-6.1 Sol \(Azure OpenAI\), Claude Opus 5.5 \(AWS Claude\), and Gemini 4.0 Argon \(Google Gemini\). Each is a restricted model, so you can't select it for your skills and agents.

### What's retiring

Claude Sonnet 4.5 retires in the November release. Claude Sonnet 4.6 replaces it. Select Claude Sonnet 4.6 for your skills and agents.

### Important notes

-   The ServiceNow large language model \(V2\) and small language model \(V2\) are deprecated for new development. Your existing skills and agents continue to work. Retirement is planned for the December release, when these models are replaced by Gemma.
-   Third-party models remain the default. You can select the Now LLM Service for your skills and agents instead of the default.

### November model availability

**Note:** This table shows model availability in commercial cloud regions. Default marks the default model for a region, Yes marks a model that is available but not the default, and No marks a model that isn't available in that region.

|Provider|Model|Type|AMS|EMEA|APJ|US|Canada|Switzerland|UK|Australia|UAE|India|
|--------|-----|----|---|----|---|---|------|-----------|---|---------|---|-----|
|Azure OpenAI|GPT-5.6 Sol|Restricted|Yes|Yes|Yes|Yes|No|No|Yes|No|No|No|
|Azure OpenAI|GPT-5.6 Luna|Restricted|Yes|Yes|No|Yes|No|No|Yes|No|No|No|
|Azure OpenAI|GPT-5.6 Terra|Restricted|Yes|Yes|No|Yes|No|No|No|No|No|No|
|Azure OpenAI|GPT-5.5|Restricted|Yes|Yes|No|Yes|No|No|No|No|No|No|
|Azure OpenAI|GPT-6.1 Sol|Restricted|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|Azure OpenAI|GPT-5.4|General|Default|Default|Default|Default|No|No|Default|Default|No|No|
|Azure OpenAI|GPT-5.4 Mini|General|Yes|Yes|Yes|Yes|No|No|Yes|No|No|No|
|Azure OpenAI|GPT-5.1|General|No|No|No|No|No|Default|No|No|Default|No|
|Azure OpenAI|GPT-5 Mini|General|No|No|No|No|No|No|No|Yes|Yes|No|
|Azure OpenAI|GPT-4.1|General|Yes|Yes|Yes|Yes|No|No|No|Yes|No|No|
|Azure OpenAI|GPT-4.1 Mini|General|Yes|Yes|Yes|Yes|No|No|No|Yes|No|No|
|AWS Claude|Claude Opus 5.5|Restricted|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|AWS Claude|Claude Sonnet 5|Restricted|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|AWS Claude|Claude Opus 5|Restricted|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|AWS Claude|Claude Opus 4.8|Restricted|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|AWS Claude|Claude Opus 4.6|Restricted|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|AWS Claude|Claude Sonnet 4.6|General|Default|Default|Default|Default|No|No|No|No|No|No|
|AWS Claude|Claude Haiku 4.5|General|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|AWS Claude|Claude Sonnet 4.5|Retiring|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|Google Gemini|Gemini 4.0 Argon|Restricted|Yes|Yes|No|Yes|No|No|No|No|No|No|
|Google Gemini|Gemini 3.8 Flash|Restricted|Yes|Yes|No|Yes|No|No|No|No|No|No|
|Google Gemini|Gemini 3.7 Flash|Restricted|Yes|Yes|No|Yes|No|No|No|No|No|No|
|Google Gemini|Gemini 3.5 Flash|General|Default|Default|Default|Default|Default|No|Default|No|No|Default|
|Google Gemini|Gemini 2.5 Flash|General|Yes|Yes|Yes|Yes|No|No|No|No|No|Yes|
|Google Gemini|Gemini 2.5 Pro|General|Yes|Yes|Yes|Yes|No|No|No|No|No|No|

### November isolated markets availability

This table shows model availability in isolated markets. Models that aren't offered in isolated markets are not listed.

|Provider|Model|Type|GCC|NSC|SPP-AU|SPP-SG|
|--------|-----|----|---|---|------|------|
|Azure OpenAI|GPT-5.6 Sol|Restricted|Yes|Yes|No|No|
|Azure OpenAI|GPT-5.6 Luna|Restricted|Yes|Yes|No|No|
|Azure OpenAI|GPT-5.1|General|Default|Default|No|No|
|Azure OpenAI|GPT-5.4|General|No|No|Default|No|
|Azure OpenAI|GPT-5 Mini|General|No|No|Yes|No|
|Azure OpenAI|GPT-4.1|General|Yes|Yes|Yes|Default|
|Azure OpenAI|GPT-4.1 Mini|General|Yes|Yes|Yes|No|
|AWS Claude|Claude Opus 4.8|Restricted|No|No|Yes|No|
|AWS Claude|Claude Sonnet 4.6|General|No|No|Default|No|
|AWS Claude|Claude Haiku 4.5|General|No|No|Yes|No|
|Google Gemini|Gemini 3.5 Flash|General|Default|Default|No|Default|

### November self-hosted availability

Gemma 4 26B-A4B continues to be available for self-hosted deployments.

## October 2026

Review the models added, retired, and made available in the October 2026 release.

The October release adds GPT-5.6 Luna, GPT-5.6 Terra, and Gemini 3.7 Flash, and begins the deprecation of the Now LLM Service V2 models.

### Default models

A default model is the model within each provider where traffic is automatically directed by default for all supported skills and agents.

-   Azure OpenAI: GPT-5.4
-   AWS Claude: Claude Sonnet 4.6
-   Google Gemini: Gemini 3.5 Flash

### New models

-   [Gemma 4 26B-A4B](https://downloads.docs.servicenow.com/resource/enus/infocard/20261110-SN-Gemma-4-model-card.pdf) \(Now LLM Service\). Available for both large and small language model use cases. You can select it for your skills and agents.
-   GPT-5.6 Luna \(Azure OpenAI\). Restricted model.
-   GPT-5.6 Terra \(Azure OpenAI\). Restricted model.
-   Gemini 3.7 Flash \(Google Gemini\). Restricted model that supports the Build Agent. You can't select it for your skills and agents.

### What's retiring

No models retire in the October release.

### Important notes

-   The ServiceNow large language model \(V2\) and small language model \(V2\) are deprecated for new development. Your existing skills and agents continue to work. Retirement is planned for the December release, when these models are replaced by Gemma.
-   Third-party models remain the default. You can select the Now LLM Service for your skills and agents instead of the default.

### October model availability

**Note:** This table shows model availability in commercial cloud regions. Default marks the default model for a region, Yes marks a model that is available but not the default, and No marks a model that isn't available in that region.

|Provider|Model|Type|AMS|EMEA|APJ|US|Canada|Switzerland|UK|Australia|UAE|India|
|--------|-----|----|---|----|---|---|------|-----------|---|---------|---|-----|
|Azure OpenAI|GPT-5.6 Sol|Restricted|Yes|Yes|Yes|Yes|No|No|Yes|No|No|No|
|Azure OpenAI|GPT-5.6 Luna|Restricted|Yes|Yes|No|Yes|No|No|Yes|No|No|No|
|Azure OpenAI|GPT-5.6 Terra|Restricted|Yes|Yes|No|Yes|No|No|No|No|No|No|
|Azure OpenAI|GPT-5.5|Restricted|Yes|Yes|No|Yes|No|No|No|No|No|No|
|Azure OpenAI|GPT-5.4|General|Default|Default|Default|Default|No|No|Default|Default|No|No|
|Azure OpenAI|GPT-5.4 Mini|General|Yes|Yes|Yes|Yes|No|No|Yes|No|No|No|
|Azure OpenAI|GPT-5.1|General|No|No|No|No|No|Default|No|No|Default|No|
|Azure OpenAI|GPT-5 Mini|General|No|No|No|No|No|No|No|Yes|Yes|No|
|Azure OpenAI|GPT-4.1|General|Yes|Yes|Yes|Yes|No|No|No|Yes|No|No|
|Azure OpenAI|GPT-4.1 Mini|General|Yes|Yes|Yes|Yes|No|No|No|Yes|No|No|
|AWS Claude|Claude Sonnet 5|Restricted|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|AWS Claude|Claude Opus 5|Restricted|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|AWS Claude|Claude Opus 4.8|Restricted|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|AWS Claude|Claude Opus 4.6|Restricted|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|AWS Claude|Claude Sonnet 4.6|General|Default|Default|Default|Default|No|No|No|No|No|No|
|AWS Claude|Claude Haiku 4.5|General|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|AWS Claude|Claude Sonnet 4.5|General|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|Google Gemini|Gemini 3.7 Flash|Restricted|Yes|Yes|No|Yes|No|No|No|No|No|No|
|Google Gemini|Gemini 3.5 Flash|General|Default|Default|Default|Default|Default|No|Default|No|No|Default|
|Google Gemini|Gemini 2.5 Flash|General|Yes|Yes|Yes|Yes|No|No|No|No|No|Yes|
|Google Gemini|Gemini 2.5 Pro|General|Yes|Yes|Yes|Yes|No|No|No|No|No|No|

### October isolated markets availability

**Note:** This table shows model availability in isolated markets. Default marks the default model for a market, Yes marks a model that is available but not the default, and No marks a model that isn't available in that market.

|Provider|Model|Type|GCC|NSC|SPP-AU|SPP-SG|
|--------|-----|----|---|---|------|------|
|Azure OpenAI|GPT-5.6 Sol|Restricted|Yes|Yes|No|No|
|Azure OpenAI|GPT-5.6 Luna|Restricted|Yes|Yes|No|No|
|Azure OpenAI|GPT-5.4|General|No|No|Default|No|
|Azure OpenAI|GPT-5.1|General|Default|Default|No|No|
|Azure OpenAI|GPT-5 Mini|General|No|No|Yes|No|
|Azure OpenAI|GPT-4.1|General|Yes|Yes|Yes|Default|
|Azure OpenAI|GPT-4.1 Mini|General|Yes|Yes|Yes|No|
|AWS Claude|Claude Opus 4.8|Restricted|No|No|Yes|No|
|AWS Claude|Claude Sonnet 4.6|General|No|No|Default|No|
|AWS Claude|Claude Haiku 4.5|General|No|No|Yes|No|
|Google Gemini|Gemini 3.5 Flash|General|Default|Default|No|Default|

### October self-hosted availability

Gemma 4 26B-A4B is available for self-hosted deployments.

## September 2026

Review the models added, retired, and made available in the September 2026 release.

The September release adds restricted models from Azure OpenAI and AWS Anthropic. Restricted models support specific features only. You can't select them for your skills and agents.

### Default models

These models are the defaults for new skills and agents in this release. Where a provider's default differs by region, the availability tables show the default for each region.

-   Azure OpenAI: GPT 5.4
-   AWS Claude: Claude Sonnet 4.6
-   Google Gemini: Gemini 3.5 Flash

### New models

-   Claude Sonnet 5 \(AWS Anthropic\). Restricted model that supports the Build Agent.
-   GPT 5.6 Sol \(Azure OpenAI\). Restricted model.

### What's retiring

No models retire in the September release.

### Important notes

-   The model card now uses **Restricted** instead of **Limited** to identify models that you can't configure. Claude Opus 4.6 and Gemini 2.5 Flash Lite use the new term. Their supported features haven't changed.
-   This release doesn't add any general purpose models. The models that you can select in the AI Admin Hub console are unchanged.

### September model availability

**Note:** This table shows model availability in commercial cloud regions. Default marks the default model for a region, Yes marks a model that is available but not the default, and No marks a model that isn't available in that region.

|Provider|Model|Type|AMS|EMEA|APJ|US|Canada|Switzerland|UK|Australia|UAE|India|
|--------|-----|----|---|----|---|---|------|-----------|---|---------|---|-----|
|Azure OpenAI|GPT 5.6 Sol|Restricted|Yes|Yes|Yes|Yes|No|No|Yes|No|No|No|
|Azure OpenAI|GPT 5.5|Restricted|Yes|Yes|No|Yes|No|No|No|No|No|No|
|Azure OpenAI|GPT 5.4|General|Default|Default|Default|Default|No|No|Default|Default|No|No|
|Azure OpenAI|GPT 5.4 Mini|General|Yes|Yes|Yes|Yes|No|No|Yes|No|No|No|
|Azure OpenAI|GPT 4.1|General|Yes|Yes|Yes|Yes|No|No|No|Yes|No|No|
|Azure OpenAI|GPT 4.1 Mini|General|Yes|Yes|Yes|Yes|No|No|No|Yes|No|No|
|Azure OpenAI|GPT 5.1|General|No|No|No|No|No|Default|No|No|Default|No|
|Azure OpenAI|GPT 5 Mini|General|No|No|No|No|No|No|No|Yes|Yes|No|
|AWS Claude|Claude Sonnet 5|Restricted|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|AWS Claude|Claude Opus 5|Restricted|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|AWS Claude|Claude Opus 4.8|Restricted|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|AWS Claude|Claude Opus 4.6|Restricted|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|AWS Claude|Claude Sonnet 4.6|General|Default|Default|Default|Default|No|No|No|No|No|No|
|AWS Claude|Claude Sonnet 4.5|General|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|AWS Claude|Claude Haiku 4.5|General|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|Google Gemini|Gemini 3.5 Flash|General|Default|Default|Default|Default|Default|No|Default|No|No|Default|
|Google Gemini|Gemini 2.5 Flash|General|Yes|Yes|Yes|Yes|No|No|No|No|No|Yes|
|Google Gemini|Gemini 2.5 Pro|General|Yes|Yes|Yes|Yes|No|No|No|No|No|No|

### September isolated markets availability

**Note:** This table shows model availability in isolated markets. Default marks the default model for a market, Yes marks a model that is available but not the default, and No marks a model that isn't available in that market.

|Provider|Model|Type|GCC|NSC|SPP-AU|SPP-SG|
|--------|-----|----|---|---|------|------|
|Azure OpenAI|GPT 5.4|General|No|No|Default|No|
|Azure OpenAI|GPT 4.1|General|Yes|Yes|Yes|Default|
|Azure OpenAI|GPT 4.1 Mini|General|Yes|Yes|Yes|No|
|Azure OpenAI|GPT 5.1|General|Default|Default|No|No|
|Azure OpenAI|GPT 5 Mini|General|No|No|Yes|No|
|AWS Claude|Claude Opus 4.8|Restricted|No|No|Yes|No|
|AWS Claude|Claude Sonnet 4.6|General|No|No|Default|No|
|AWS Claude|Claude Haiku 4.5|General|No|No|Yes|No|
|Google Gemini|Gemini 3.5 Flash|General|No|No|No|Default|

### September self-hosted availability

No models are available for self-hosted deployments in this release.

## August 2026

Review the models added, retired, and made available in the August 2026 release.

The August release adds a restricted model from Azure OpenAI. Restricted models support specific features only. You can't select them for your skills and agents.

### Default models

These models are the defaults for new skills and agents in this release. Where a provider's default differs by region, the availability tables show the default for each region.

-   Azure OpenAI: GPT 5.4
-   AWS Claude: Claude Sonnet 4.6
-   Google Gemini: Gemini 3.5 Flash

### New models

GPT 5.5 \(Azure OpenAI\). Restricted model.

### What's retiring

No models retire in the August release.

### Important notes

Claude Opus 4.8 and Claude Opus 4.6 are restricted in this release. You can't select them for your skills and agents.

### August model availability

**Note:** This table shows model availability in commercial cloud regions. Default marks the default model for a region, Yes marks a model that is available but not the default, and No marks a model that isn't available in that region.

|Provider|Model|Type|AMS|EMEA|APJ|US|Canada|Switzerland|UK|Australia|UAE|India|
|--------|-----|----|---|----|---|---|------|-----------|---|---------|---|-----|
|Azure OpenAI|GPT 5.5|Restricted|Yes|Yes|No|Yes|No|No|No|No|No|No|
|Azure OpenAI|GPT 5.4|General|Default|Default|Default|Default|No|No|No|Default|No|No|
|Azure OpenAI|GPT 5.4 Mini|General|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|Azure OpenAI|GPT 4.1|General|Yes|Yes|Yes|Yes|No|No|No|Yes|No|No|
|Azure OpenAI|GPT 4.1 Mini|General|Yes|Yes|Yes|Yes|No|No|No|Yes|No|No|
|Azure OpenAI|GPT 5.1|General|No|No|No|No|No|Default|No|No|Default|No|
|Azure OpenAI|GPT 5 Mini|General|No|No|No|No|No|No|No|Yes|Yes|No|
|AWS Claude|Claude Opus 4.8|Restricted|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|AWS Claude|Claude Opus 4.6|Restricted|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|AWS Claude|Claude Sonnet 4.6|General|Default|Default|Default|Default|No|No|No|No|No|No|
|AWS Claude|Claude Haiku 4.5|General|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|AWS Claude|Claude Sonnet 4.5|General|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|Google Gemini|Gemini 3.5 Flash|General|Default|Default|Default|Default|No|No|Default|No|No|Default|
|Google Gemini|Gemini 2.5 Flash|General|Yes|Yes|Yes|Yes|No|No|No|No|No|Yes|
|Google Gemini|Gemini 2.5 Pro|General|Yes|Yes|Yes|Yes|No|No|No|No|No|No|

### August isolated markets availability

**Note:** This table shows model availability in isolated markets. Default marks the default model for a market, Yes marks a model that is available but not the default, and No marks a model that isn't available in that market.

|Provider|Model|Type|GCC|NSC|SPP-AU|SPP-SG|
|--------|-----|----|---|---|------|------|
|Azure OpenAI|GPT 5.4|General|No|No|Default|No|
|Azure OpenAI|GPT 4.1|General|Yes|Yes|Yes|Default|
|Azure OpenAI|GPT 4.1 Mini|General|Yes|Yes|Yes|No|
|Azure OpenAI|GPT 5.1|General|Default|Default|No|No|
|Azure OpenAI|GPT 5 Mini|General|No|No|Yes|No|
|Google Gemini|Gemini 3.5 Flash|General|No|No|No|Default|

### August self-hosted availability

No models are available for self-hosted deployments in this release.

## July 2026

Review the models added, retired, and made available in the July 2026 release.

The Now LLM Service model strategy has moved toward integrated model provider flexibility. Store application updates have started shipping, and the default model for base system skills and agents is changing from the Now LLM Service to an integrated third-party model provider. If you haven't changed the default model for a skill, that skill uptakes the new default.

### Default models

A default model is the model within each provider where traffic is automatically directed by default for all supported skills and agents.

-   Azure OpenAI: GPT-5.5
-   AWS Claude: Claude Opus 4.8
-   Google Gemini: Gemini 3.5 Flash

### New models

-   [GPT-5.5](https://downloads.docs.servicenow.com/resource/enus/infocard/third-party-llm.pdf) \(Azure OpenAI\). General purpose model.
-   [GPT-5.4](https://downloads.docs.servicenow.com/resource/enus/infocard/third-party-llm.pdf) \(Azure OpenAI\). General purpose model.
-   [GPT-5.4 Mini](https://downloads.docs.servicenow.com/resource/enus/infocard/third-party-llm.pdf) \(Azure OpenAI\). General purpose model.
-   [Gemini 3.5 Flash](https://downloads.docs.servicenow.com/resource/enus/infocard/third-party-llm.pdf) \(Google Gemini\). General purpose model.

### What's retiring

GPT-5.2 is deprecated and is no longer available as a model option. Migrate to GPT-5.4. Update your model configuration records to select GPT-5.4. References to GPT-5.2 aren't redirected automatically.

### Important notes

-   The integrated third-party model providers are Google Gemini, AWS Claude, and Azure OpenAI.
-   If you have already selected a model provider, that configuration is preserved. The update doesn't overwrite an explicit selection.
-   The change to the default model provider doesn't remove access to the Now LLM Service. You can still select it for your skills and agents if you require a ServiceNow hosted model.
-   To select a model provider other than the default, review the providers that are allowed for your instance in AI Control Tower. Navigate to **Configurations** &gt; **Controls** &gt; **AI model providers**, and then make your changes in the AI Admin Hub Center by navigating to **Settings** &gt; **Manage AI Models** &gt; **Manage Model Providers**.
-   Update prompt and generative AI configuration records that use generic large or small model references. Reference a specific supported model by name instead.

### July model availability

**Note:** This table shows model availability in commercial cloud regions. Default marks the default model for a region, Yes marks a model that is available but not the default, and No marks a model that isn't available in that region.

|Provider|Model|Type|AMS|EMEA|APJ|US|Canada|Switzerland|UK|Australia|UAE|India|
|--------|-----|----|---|----|---|---|------|-----------|---|---------|---|-----|
|Azure OpenAI|GPT-5.5|General|Default|Default|No|Default|No|No|No|No|No|No|
|Azure OpenAI|GPT-5.4|General|Yes|Yes|Default|Yes|No|No|No|Default|No|No|
|Azure OpenAI|GPT-5.4 Mini|General|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|Azure OpenAI|GPT-5.2|General|Yes|Yes|Yes|Yes|No|No|No|Yes|No|No|
|Azure OpenAI|GPT-5 Mini|General|Yes|Yes|Yes|Yes|No|No|No|Yes|No|No|
|Azure OpenAI|GPT-5.1|General|No|No|No|No|No|Default|No|No|No|No|
|Azure OpenAI|GPT-4.1|General|Yes|Yes|Yes|Yes|No|No|No|Yes|No|No|
|Azure OpenAI|GPT-4.1 Mini|General|Yes|Yes|Yes|Yes|No|No|No|Yes|No|No|
|AWS Claude|Claude Opus 4.8|General|Default|Default|Default|Default|No|No|No|No|No|No|
|AWS Claude|Claude Opus 4.6|General|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|AWS Claude|Claude Sonnet 4.6|General|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|AWS Claude|Claude Haiku 4.5|General|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|AWS Claude|Claude Sonnet 4.5|General|Yes|Yes|Yes|Yes|No|No|No|No|No|No|
|Google Gemini|Gemini 3.5 Flash|General|Default|Default|Default|Default|No|No|Default|No|No|Default|
|Google Gemini|Gemini 2.5 Flash|General|Yes|Yes|Yes|Yes|No|No|No|No|No|Yes|
|Google Gemini|Gemini 2.5 Pro|General|Yes|Yes|Yes|Yes|No|No|No|No|No|No|

### July isolated markets availability

This table shows model availability in isolated markets. Default marks the default model for a market, Yes marks a model that is available but not the default, and No marks a model that isn't available in that market. Models that aren't offered in isolated markets are not listed.

|Provider|Model|Type|GCC|NSC|SPP-AU|SPP-SG|
|--------|-----|----|---|---|------|------|
|Azure OpenAI|GPT-5.4|General|No|No|Default|No|
|Azure OpenAI|GPT-5.2|General|No|No|Yes|No|
|Azure OpenAI|GPT-5 Mini|General|No|No|Yes|No|
|Azure OpenAI|GPT-5.1|General|Default|Default|No|No|
|Azure OpenAI|GPT-4.1|General|Yes|Yes|Yes|Default|
|Azure OpenAI|GPT-4.1 Mini|General|Yes|Yes|Yes|No|

### July self-hosted availability

No models are available for self-hosted deployments in this release.

## June 2026

Review the models added, retired, and made available in the June 2026 release.

The June release includes updates to third-party model defaults. It also contains a change to the default reasoning effort setting for GPT-5 Mini, and the retirement of the Now LLM long-term support \(LTS\) SKU.

### New models

No models are added in the June release.

### What's retiring

-   Claude Sonnet 4.0 retires. References are redirected on the backend and no action is required.
    -   `claude_large` / Claude 4.0 Sonnet redirects to Claude 4.5 Sonnet
    -   `claude_small` / Claude 4.0 Sonnet redirects to Claude 4.5 Sonnet
-   The Now LLM long-term support \(LTS\) model SKU is retired. ServiceNow no longer offers this SKU.

### Important notes

-   Teams that did not update their third-party default model versions to the latest available versions in the May release must do so in the June release. GAIC 13.1.2 is the required version for this update.
-   The default `reasoning_effort` setting for GPT-5 Mini has changed from `none` to `minimal`. This change is included in GAIC Snapshot 14.0.0, which is compatible with Now Assist for Platform 12.0.0.
-   If you explicitly set `reasoning_effort` in your generative AI config additional properties, verify there are no unexpected effects. If you have `reasoning_effort: none` set in additional properties, update the value to `minimal`.

### June model availability

**Note:** No models are added in the June release, so there is no availability data for this release.

## May 2025

Review the Now LLM Service model improvements released in May 2025.

An advanced 12B general-purpose small language model \(SLM\) with a singular, high-performance architecture that supports a wide range of tasks in ServiceNow’s context was released. Fine-tuned on Mistral-Nemo-12B-Instruct, this model is designed and optimized for tasks like Agent Assist, Text-to-Flow, Text-to-Cypher, Safety &amp; Content Moderation and Text-to-Code.

Key Enhancements:

-   Enhanced instruction adherence: Improved the model’s capability to accurately interpret and follow user instructions, ensuring that the model can better understand and execute complex commands. Leading to more precise and reliable outcomes than previous releases.
-   Increased context window: Increased context window from 16K to 32K, enabling the model to better understand long-form inputs. This increase maintains coherence over extended interactions, and supports more complex tasks with richer contextual awareness.
-   Improved multilingual proficiency: Boosted performance across languages compared to previous releases, with notable enhancements in Japanese processing.
-   Optimized for ServiceNow workflow related capabilities: Extended support coverage for Text-to-Flow, and improved the performance of Text-to-Code, Text-to-Cypher etc.
-   Continuously enhanced model deployment consolidation: Integrates ServiceNow-related tasks into a single model, reducing system complexity at the same time while elevating overall performance.

## March 2025

Review the Now LLM Service model improvements released in March 2025.

A powerful 12B general-purpose small language model \(SLM\) designed to enhance a wide range of applications, including text-to-code and agent use cases was released. Fine-tuned on Mistral-Nemo-12B, it streamlines deployment and consolidates multiple functionalities into a singular, architecture.

Key Enhancements:

-   Optimized to fulfill use cases: Enhances case summarization, chat summarization, resolution notes, and knowledge base generation across supported languages, including improvements in Japanese quality.
-   Superior text-to-code and text-to-cypher performance: Delivers major advancements in Glide JavaScript and generic JavaScript editing and generation, along with improved accuracy in query generation and execution for structured databases.
-   Robust content moderation and safety: Provides stronger protection against adversarial prompts, jail-breaking attempts, and harmful content generation, ensuring safer deployment with built-in content filtering.
-   Unified model deployment:integrates ServiceNow-related tasks into a single model, thereby reducing system complexity while elevating overall performance.
-   Improved instruction adherence: Delivers better instruction following and consistency across varying levels of prompt and instruction strictness than the current text-to-text NowLLM.

## November 2024

Review the Now LLM Service improvements released in November 2024.

Several key improvements were added to the Now LLM Service that are aimed at enhancing performance and quality.

-   Multilingual support: Now LLM Service supports 8 additional languages, enabling global teams to use the model in their native languages.

    The supported languages are: English, German, French, Japanese, Dutch, French Canadian, Spanish, Brazilian Portuguese, and Italian.

-   JSON format support: The model now provides output in JSON format, making it easier for developers to integrate with various applications and automate workflows seamlessly.
    -   Deterministic responses: JSON mode ensures structured, consistent output, which improves predictability and reliability when integrating with applications.
    -   Error reduction: Unlike free-form text mode, JSON responses are less prone to format errors or stray characters, minimizing integration issues.
    -   Lower token consumption: The fixed structure of JSON can reduce token usage, making it more efficient and cost-effective for applications with high response frequency.
-   Improvements in instruction following: The model has been fine-tuned to understand and follow instructions more precisely. This enables the model to deliver more to-the-point and actionable responses, helping users get the information they need faster and more efficiently.

