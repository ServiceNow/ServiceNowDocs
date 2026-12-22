---
title: ServiceNow Otto for Hardware Asset Management \(HAM\) release notes
description: The ServiceNow Otto for Hardware Asset Management \(HAM\) application brings agentic AI to Hardware Asset Management. See the following sections for release notes by version.Starting this version, AI agents, AI skills, triggers of agentic workflows, and agentic workflows are inactive by default. Administrators with the system administrator or sn\_aia.admin role must activate them before use.This version includes support for Gemma, a third-party LLM.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/release-notes/servicenow-otto-for-ham-rn-static.html
release: australia
topic_type: topic
last_updated: "2026-10-05"
reading_time_minutes: 1
breadcrumb: [Asset Management release notes, Product release notes]
---

# ServiceNow Otto for Hardware Asset Management \(HAM\) release notes

The ServiceNow Otto for Hardware Asset Management \(HAM\) application brings agentic AI to Hardware Asset Management. See the following sections for release notes by version.

## About ServiceNow Otto for Hardware Asset Management \(HAM\)

-   Automate repetitive sourcing tasks and reduce workload on asset managers.
-   Reduce response and resolution time for hardware and repair requests.
-   Consolidate asset data across related records and identify action items with AI-generated analysis.

See [ServiceNow Otto for Hardware Asset Management \(HAM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/it-asset-management/now-assist-ham.md) for more information.

**Important:** For Now LLM Service model updates for each release, see [Model provider updates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/now-llm-model-updates.md).

## Activation and other requirements

-   **Activation information**

    Install ServiceNow Otto for Hardware Asset Management \(HAM\) by requesting it from the ServiceNow Store. Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).


**Parent Topic:**[Asset Management release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/it-asset-management-rn-landing.md)

## Version 5.3.0

Starting this version, AI agents, AI skills, triggers of agentic workflows, and agentic workflows are inactive by default. Administrators with the system administrator or sn\_aia.admin role must activate them before use.

### What's changed

-   **All generative AI skills, AI agents, and agentic workflows are inactive by default**

    Starting with the December 2026 release, all AI assets \(generative AI skills, AI agents, triggers of agentic workflows, and agentic workflows\) will be OFF by default. If you're actively using AI assets, those will remain ON after the upgrade. To turn on generative AI skills use the [AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/configure-a-now-assist-skill.md). To turn on AI agents, agentic workflows, or AI specialists, use [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/aias-landing.md).


## Version 5.1.0

This version includes support for Gemma, a third-party LLM.

### What's deprecated or removed

-   **Now LLM Service**

    Starting with the October 2026 release, Gemma 4 joins our growing portfolio of open-weight models available through Now LLM Service. The latest industry advancements are available alongside sovereignty-focused options. All models are hosted and governed by ServiceNow with the same infrastructure and data protections. Older models will remain available for existing published AI skills, agents, and agentic workflows, but will no longer be available for new development or configuration. For details, see [KB3066214: ServiceNow Otto Model Upgrades](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3066214) article in the Now Support Knowledge Base.


