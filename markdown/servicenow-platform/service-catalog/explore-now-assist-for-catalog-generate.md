---
title: Exploring AI Authoring for Catalog Builder
description: Learn how the AI Authoring for Catalog Builder application helps you to create catalog items by simply describing them. AI generates catalog items with more detailed descriptions and question labels.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/service-catalog/explore-now-assist-for-catalog-generate.html
release: australia
product: Service Catalog
classification: service-catalog
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 2
keywords: [generative AI, AI Authoring for Catalog Builder]
breadcrumb: [AI Authoring for Catalog Builder, Service Catalog, Manage service capabilities, Extend ServiceNow AI Platform capabilities]
---

# Exploring AI Authoring for Catalog Builder

Learn how the AI Authoring for Catalog Builder application helps you to create catalog items by simply describing them. AI generates catalog items with more detailed descriptions and question labels.

## AI Authoring for Catalog Builder overview

In Catalog Builder, you can describe the catalog item you want, and AI generates the catalog item for you.

The application uses the Catalog item generation skill to create catalog items. For more information about the skill, see [Catalog item generation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-catalog/now-assist-catalog-item-generation.md).

**Note:** You must be assigned the catalog\_builder\_editor role to create catalog items using AI.

## AI Authoring for Catalog Builder benefits

<table id="table_oyr_kff_cbc"><thead><tr><th>

Benefit

</th><th>

Feature

</th><th>

Roles

</th></tr></thead><tbody><tr><td>

-   Catalog items of your choice: Describe your item, and it's generated for you by AI.
-   Tailored catalog items: Provide specific details, and AI tailors catalog items to your needs. It's customizable, so you can confirm every items fits the specifications you need.
-   Professional descriptions: Get descriptions and question labels automatically. AI crafts compelling narratives, enhancing your catalog's professionalism.

</td><td>

[Create catalog items using AI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-catalog/create-catalog-item-using-now-assist.md)

</td><td>

catalog\_builder\_editor

</td></tr></tbody>
</table>**Note:**

AI generates only the entities that Catalog Builder supports. The limitations of Catalog Builder apply to AI Authoring for Catalog Builder as well. For more information about the limitations of Catalog Builder, see [Limitations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-catalog/catalog-builder.md) of Catalog Builder.

## Models for AI authoring

Each AI authoring skill comes with one or more configurations. A configuration pairs the skill with a model from a specific provider. Supported providers include Anthropic, Google, OpenAI \(through Azure OpenAI\), and Now LLM.

Each configuration is either active or inactive, and one configuration per skill is set as the default. As an admin, you can change the model a skill uses.

AI authoring skills are provided with configurations for models from Anthropic, Google, OpenAI through Azure OpenAI,and Now LLM.

The following table lists the models for the Catalog Creation skill.

|Configuration|Provider|Model ID|
|-------------|--------|--------|
|Create catalog: standard catalog item|Azure OpenAI \(GPT Large\)|gpt-5.4|
|Create catalog: record producer|Azure OpenAI \(GPT Large\)|gpt-5.4|

The following table lists the models for the refine skill. Each model has configurations for the shorten, elaborate, and generate actions.

|Configuration|Provider|Model ID|
|-------------|--------|--------|
|Refine skill|Anthropic|claude-haiku-4-5|
|Refine skill|Azure OpenAI \(GPT small\)|gpt-5.4-mini|
|Refine skill|Google \(Gemini small\)|gemini-3.5-flash|
|Refine skill|Google \(Gemma\)|gemma\_4\_26b\_a4b\_it|

**Parent Topic:**[AI Authoring for Catalog Builder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-catalog/now-assist-for-catalog-generation.md)

**Related topics**  


[Configuring plugins and skills in AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/configuring-na-landing.md)

