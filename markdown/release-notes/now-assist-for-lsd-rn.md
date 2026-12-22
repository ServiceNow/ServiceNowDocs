---
title: ServiceNow Otto for Legal Service Delivery \(LSD\) release notes
description: The ServiceNow Otto for Legal Service Delivery \(LSD\) application leverages generative AI capabilities to summarize a legal request or legal matter. This summary can help you understand context quickly so you can then refresh the summary and add context to the work notes. ServiceNow Otto for Legal Service Delivery \(LSD\) was enhanced and updated in the Brazil release.Resolve General Legal Requests automatically using the legal operations AI specialist agent, which searches knowledge articles and historical legal request data to identify matching resolutions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/now-assist-for-lsd-rn.html
release: brazil
topic_type: topic
last_updated: "2026-03-12"
reading_time_minutes: 2
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Legal Service Delivery release notes, Employee Service Management release notes, Product release notes]
---

# ServiceNow Otto for Legal Service Delivery \(LSD\) release notes

The ServiceNow Otto for Legal Service Delivery \(LSD\) application leverages generative AI capabilities to summarize a legal request or legal matter. This summary can help you understand context quickly so you can then refresh the summary and add context to the work notes. ServiceNow Otto for Legal Service Delivery \(LSD\) was enhanced and updated in the Brazil release.

## About ServiceNow Otto for Legal Service Delivery \(LSD\)

-   ServiceNow Otto is the new AI experience brand. This change is reflected in the name of ServiceNow products, including ServiceNow Otto for Legal Service Delivery \(LSD\). Check your entitlements to determine your access to specific features.
-   Disclose conflicts of interest using natural language from ServiceNow Otto in Virtual Agent rather than having to fill out intake forms.
-   Legal Request and Matter summarization now considers data from extended practice area tables when summarizing.

**Important:** For Now LLM Service model updates for each release, see [Model provider updates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-llm-model-updates.md).

## Activation and other requirements

**Important:** ServiceNow Otto for Legal Service Delivery \(LSD\) is available in the ServiceNow Store. For details, see the "Activation information" section of these release notes.

-   **Activation information**

    Install ServiceNow Otto for Legal Service Delivery \(LSD\) by requesting it from the ServiceNow Store. Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).


**Parent Topic:**[Legal Service Delivery release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/lsd-rn-landing-page.md)

## Version 1.9.10

Resolve General Legal Requests automatically using the legal operations AI specialist agent, which searches knowledge articles and historical legal request data to identify matching resolutions.

### What's new

-   **[Legal operations AI specialist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/ztsd-lsd.md)**

    The legal operations AI specialist agent searches knowledge articles and historical legal request data to identify matching resolutions and close eligible General Legal Requests. When a matching resolution is not found, the agent returns the request to the **New** state for human follow-up. If the triage legal request agentic workflow is enabled, it triggers when the legal request returns to the **New** state.


### What's changed

-   **[ServiceNow Otto for Legal Service Delivery \(LSD\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/now-assist-lsd-exploring.md)**

    Starting with the December 2026 release, many AI assets \(generative AI skills, AI agents, agentic workflows, and AI specialists\) will be OFF by default. If you're actively using AI assets, those will remain ON after the upgrade. To turn on generative AI skills use the [AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-a-now-assist-skill.md). To turn on AI agents, agentic workflows, or AI specialists, use [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aias-landing.md).


To turn on the AI assets for ServiceNow Otto for Legal Service Delivery \(LSD\), see [AI capabilities for ServiceNow Otto for Legal Service Delivery \(LSD\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/now-assist-lsd-configuring.md).

