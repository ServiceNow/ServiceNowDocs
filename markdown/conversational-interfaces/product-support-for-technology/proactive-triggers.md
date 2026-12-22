---
title: Exploring Proactive Triggers
description: Proactive Triggers is a ServiceNow Store application that is available to all Virtual Agent chat widget and Agent Chat customers by default. Proactive Triggers can increase adoption of Virtual Agent by proactively sending context-specific messages to end users.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/conversational-interfaces/product-support-for-technology/proactive-triggers.html
release: brazil
product: Product Support for Technology
classification: product-support-for-technology
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Proactive Triggers, Manage people and work, Conversational Interfaces]
category: translation-type:source
solution_area: Platform
solution_area_id: SOLU014
---

# Exploring Proactive Triggers

Proactive Triggers is a ServiceNow® Store application that is available to all Virtual Agent chat widget and Agent Chat customers by default. Proactive Triggers can increase adoption of Virtual Agent by proactively sending context-specific messages to end users.

## Proactive Triggers capabilities

The Proactive Triggers rich text pop-up messages provide users with actions according to real-time Proactive Triggers data. When end users engage with the Proactive Triggers message, the Virtual Agent opens. If there’s a Virtual Agent topic associated with the action, the topic runs. If buttons are presented to end users \(a maximum of three\), they can select the most relevant button to run the associated Virtual Agent topic. Proactive Triggers can be used with large language model \(LLM\) topics if ServiceNow Otto for Virtual Agent is set up. Proactive Triggers can also be used with Agent Chat to connect customers to a live agent in configurations without Virtual Agent. For more information about the Proactive Triggers process, see [Proactive Triggers use cases and process](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/product-support-for-technology/how-proactive-triggers-work.md).

Proactive Triggers admins use Proactive Triggers rules to define when, where, and how to engage with customers. Proactive Triggers actions define what the rule does, using several key fields. Admins customize these rules and actions based on when and how their customers are most likely in need of help. For example, customers may need help when ordering equipment, opening an incident or case, or viewing information in a Knowledge Base article. Proactive Triggers rules can be applied to any defined URL, including any portal URL, catalog item, or external site. Proactive Triggers rules can be applied to the Proactive Triggers API after the **Proactive Trigger on Search** business rule and related trigger type, rule, and action are enabled. For additional information and an example of the Proactive Triggers API script, see [ProactiveTriggerAPI - Scoped](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/server-api-reference/ProactiveTriggerScopedAPI.md).

## Proactive Triggers examples

The Proactive Triggers feature uses rules and related actions based on those rules to present messages to end users. These rules and actions are context-specific and are based on real-time data gathered as end users navigate across portal pages or through the Proactive Triggers API call.

By default, the Proactive Triggers feature includes these sample rules: Virtual Agent greeting and Chat welcome message when a live agent is available.

See the following table for information about the default sample rules. The images in the Example column are all of standard chat, but this feature works the same in enhanced chat.

**Note:** Depending on the plugins installed, you might see only one of these rules, or you might see other rules.

<table id="table_hzy_gz2_bxb"><thead><tr><th>

Sample rule

</th><th>

Description

</th><th>

Example

</th></tr></thead><tbody><tr><td>

Virtual Agent greeting

</td><td>

This rule gives a sample welcome message to end users on a portal page. This message introduces the Virtual Agent to both internal and external end users.

</td><td>

\[Omitted image "welcome-message-sample.png"\] Alt text: Sample welcome message on portal.

</td></tr><tr><td>

Chat welcome message when a live agent is available

</td><td>

This rule gives a sample welcome message to end users when the chat widget is configured for Live Agent only. This message introduces Agent Chat to end users.**Note:** This message appears only if you have the Advanced Work Assignment \(AWA\) plugin \(agent chat\) installed.

</td><td>

\[Omitted image "live-agent-sample-rule.png"\] Alt text: Sample welcome message from a live agent.

</td></tr></tbody>
</table>After a rule is created, the admin creates one or more actions that are triggered by the rule. Actions define the messages that end users see based on the rule and the next steps available for the end users to take. These messages are displayed differently depending on the selected action type.

See the following table for information about action type examples. The images in the Example column are all of standard chat, but this feature works the same in enhanced chat.

|Action type|Description|Example|
|-----------|-----------|-------|
|Message only|End users see an HTML pop-up message.|\[Omitted image "pt-message-only-action-type.png"\] Alt text: Proactive Triggers message only.|
|Message that launches a virtual agent topic|End users see an HTML pop-up message that directs them to an available Virtual Agent topic.|\[Omitted image "pt-message-launches-va-topic.png"\] Alt text: Proactive Triggers message that launches a Virtual Agent topic.|
|Message that launches a selection of virtual agent topics|End users see an HTML pop-up message with up to three suggested action buttons that direct them to a relevant Virtual Agent topic.|\[Omitted image "pt-message-launches-multi-buttons-va-topics.png"\] Alt text: Proactive Triggers message that launches a selection of virtual agent topics.|

You can customize the appearance of the Proactive Triggers message. For example, you can change the sidebar color of the message. For more information about customization, see [Configure Agent Chat in a portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/configure-va-in-sp.md).

