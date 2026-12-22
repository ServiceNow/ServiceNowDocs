---
title: Assistant assessment check results
description: Assessment checks evaluate the AI readiness of your assistant. The checks find configuration problems that affect answers, chat display, and upgrades.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/conversational-interfaces/virtual-agent/assistant-health-check-results.html
release: brazil
product: Virtual Agent
classification: virtual-agent
topic_type: reference
last_updated: "2026-12-10"
reading_time_minutes: 4
breadcrumb: [ServiceNow Otto for Virtual Agent reference, Reference, Virtual Agent, Conversational Interfaces]
category: translation-type:source
solution_area: Platform
solution_area_id: SOLU014
---

# Assistant assessment check results

Assessment checks evaluate the AI readiness of your assistant. The checks find configuration problems that affect answers, chat display, and upgrades.

## About assistant assessment checks

Assistant-level assessment checks examine each active assistant on your instance and list assistants that have issues.

Each check has a rating \(Critical, Warning, or Passing\), and each result includes a link to where you can fix the issue.

Inactive assistants are also checked, but only for informational purposes. The assistant shows **Assistant is inactive**, and the issue. The assistant rating counts as passing and doesn’t impact the score. After you activate an assistant, you can rerun the assessment to check for other issues.

Role required: admin or virtual\_agent\_admin \(for Assistant Designer\), and sn\_na\_center.nac\_user \(to view results in AI Admin Center\)

To view the assistant assessment checks, navigate to **Assistant Designer** &gt; **Resources** panel, and select the **Check AI readiness for virtual agent** link. The AI readiness dashboard in the AI Admin Center appears. Filter for **Virtual Agent**.

For more information about ratings or the dashboard, see [Increasing AI readiness in AI Admin Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-center-using-readiness-evaluation.md).

\[Omitted image "sno-aiac-health-checks-1226.png"\] Alt text: View assistant assessment checks in AI Admin Center

## Knowledge and catalog content

|Check|Description|
|-----|-----------|
|Assistants with inactive, unpublished, or expired knowledge articles|Knowledge articles are what an assistant answers from. An article only counts if it’s published, active, and not expired.|
|Assistants with inactive or not conversational catalog items|Catalog items let users make requests in chat, such as ordering a laptop. To appear in chat, an item must be active and conversational.|
|Assistants with unindexed search sources|Search sources must be added and indexed for the Q&amp;A and catalog skills to work in chat. If both skills are turned off, there is nothing to index and this check passes.|

## Setup topics and fallback

|Check|Description|
|-----|-----------|
|Assistants with missing or inactive setup topics|Setup topics control key parts of the chat experience. Greeting, error, and fallback topics must be active. Closing and live agent topics are optional. All setup topics are active.|
|Assistants with inactive or missing out-of-the-box setup topics and/or search application|Each assistant comes with out-of-the-box setup topics \(greeting, error, fallback\) and a default search application. A missing or inactive setup topic can stop the assistant from greeting users, handling errors or falling back when it can't help. A customized topic or search application may not receive changes from upgrades. Review each customized record to confirm the changes are intentional.|
|Assistants with incorrect fallback configuration|An assistant uses fallback topics when it can't answer a request. It needs to point to an active item, such as a catalog request, a topic, or an AI fallback. All assistants have correct fallback configuration.|

## Skills, channels, and access

|Check|Description|
|-----|-----------|
|Assistants with inactive, or not visible and discoverable promoted skills|Promoted skills are the suggested actions when users open an assistant in chat. A promoted skill only works if it’s linked to the assistant, turned on as active, and set to be visible and discoverable.|
|Assistants with guest access enabled|Guest access lets people use an assistant without signing in. This can be appropriate for public experiences, but it also makes the assistant available to unauthenticated users.|
|Assistant with missing display experience|An assistant needs at least one active channel in display experience to be reachable.|
|Assistants with missing access configurations for auto-suggestions|Auto-suggestions use a suggestion reader group to determine who can see suggestions. Without this configuration, suggestions may not appear. Auto-suggestions have the required access configuration.|

## Instance properties

|Check|Description|
|-----|-----------|
|Instance properties not at recommended values|Instance properties control how assistants behave across the whole instance, such as how much conversation history they keep and how many turns a user can take. Values not at the recommended settings may cause assistants to behave differently than expected. All instance properties are at recommended values.|

## Plugins, customizations, and upgrade readiness

|Check|Description|
|-----|-----------|
|ServiceNow Otto plugins with incorrect installed version|ServiceNow Otto plugins need to be at the version ServiceNow Otto suite expects. Different versions may cause compatibility issues.|
|Virtual agent plugins with customizations or skipped updates|Plugin customizations or skipped updates can cause installed content to differ from the standard version, even when the plugin version is correct.|
|Custom business rules on assistant tables|Custom business rules on assistant tables can change assistant data or affect upgrades. Review these rules to confirm that the behavior is intentional.|
|Customized portal widgets|Portal widgets are the building blocks of the assistant's chat and search pages. A widget counts as customized when an update set has changed it or a customization record tracks it. Upgrades skip a widget changed by an update set, so it may not receive fixes and new features. Review each customized widget to confirm the changes are intentional.|

## LLM providers

|Check|Description|
|-----|-----------|
|Which LLM providers are configured?|An LLM provider generates the responses for generative AI features. The provider selection applies to the whole instance, not to one assistant, and each feature group listed uses the provider selected for it. Without a selected provider, these features can't generate responses.|

**Parent Topic:**[ServiceNow Otto for Virtual Agent reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/virtual-agent/now-assist-in-va-reference.md)

