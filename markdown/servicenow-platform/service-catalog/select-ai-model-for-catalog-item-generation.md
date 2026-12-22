---
title: Select an AI model provider for catalog item generation
description: The Catalog item generation skill uses a model provider that an administrator selects in AI Admin Hub. You can use the default third-party provider, or switch to another supported provider, including Now LLM Service.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/service-catalog/select-ai-model-for-catalog-item-generation.html
release: australia
product: Service Catalog
classification: service-catalog
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 1
breadcrumb: [Configuring AI in Catalog Builder, AI Authoring for Catalog Builder, Service Catalog, Manage service capabilities, Extend ServiceNow AI Platform capabilities]
---

# Select an AI model provider for catalog item generation

The Catalog item generation skill uses a model provider that an administrator selects in AI Admin Hub. You can use the default third-party provider, or switch to another supported provider, including Now LLM Service.

## Before you begin

Role required: admin or sn\_nowassist\_admin.nsa\_admin

## About this task

Supported providers and models vary by release and region. To see which model the skill currently uses, check the LLM service column in the AI Admin Hub skill list.

## Procedure

1.  Navigate to **All** &gt; **AI Admin Hub** &gt; **Settings** &gt; **Manage AI models**.

2.  Select **Manage model providers**.

3.  Select the Catalog item generation skill \(or its skill group\) and choose **Edit model provider**.

4.  Select the provider and model you want to use.

5.  If prompted, review and consent to any region scope change.

6.  Select **Save and activate**.

    **Note:** Changing the provider affects every skill in the same skill group.


**Parent Topic:**[Configuring AI in Catalog Builder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/service-catalog/configuring-catalog-item-generation.md)

