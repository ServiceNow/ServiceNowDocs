---
title: Proactive Triggers use cases and process
description: Example use cases illustrate how information flows through the Proactive Triggers process.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/conversational-interfaces/product-support-for-technology/how-proactive-triggers-work.html
release: brazil
product: Product Support for Technology
classification: product-support-for-technology
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Explore, Proactive Triggers, Manage people and work, Conversational Interfaces]
category: translation-type:source
solution_area: Platform
solution_area_id: SOLU014
---

# Proactive Triggers use cases and process

Example use cases illustrate how information flows through the Proactive Triggers process.

## Proactive Triggers use cases

Proactive Triggers are useful in various scenarios. Explore the following example use cases to determine how to use Proactive Triggers effectively for your organization.

-   An admin creates a Proactive Triggers rule that runs when a user views a knowledge article containing the keyword “VPN” \(or any other keyword that has a matching Virtual Agent topic\). The admin configures the rule to run the VPN Connectivity Virtual Agent conversation, which proactively helps the user resolve the VPN issues.
-   An admin creates a Proactive Triggers rule that runs when a user views any catalog item with a short description that includes a specific keyword, such as “laptop.” The admin configures the rule to connect the user to a live agent, using the Live Agent Support topic, which proactively helps the user get assistance in ordering a laptop.

You can also use Proactive Triggers to engage with customers in more complex scenarios. Admin users can create multiple rules using different delay times and different user criteria to create a customized user experience. For more information about configuring more complex scenarios, see [Multiple Proactive Triggers rules and actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/product-support-for-technology/multiple-rules-and-actions.md).

## Proactive Triggers process

1.  Whenever an end user navigates to a page enabled by Proactive Triggers, Proactive Triggers reads the page URL or called API to determine if any Proactive Triggers rules should run.
2.  During this analysis, Proactive Triggers determines the trigger type source.

    |Web browsing \(client side\)|Trigger type|
    |----------------------------|------------|
    |Knowledge Base pages|Knowledge|
    |Service Catalog pages|Catalog Item|
    |Portal home pages|Portal Home|
    |All other portal pages|URL|

    |System API \(server side\)|Trigger type|
    |--------------------------|------------|
    |Search event on portal pages|Search Event|

3.  Next, Proactive Triggers evaluates all the Proactive Triggers rules for that trigger type one by one until a matching rule is found.

    **Note:** Rules are created with the required fields **Delay time** and **Order**. During the rule matching process, rules are analyzed in ascending order, according to the order number assigned. If the delay time is reached before the order number, the delay time takes precedence.

4.  After a rule is matched, the rule's actions are evaluated one by one. This evaluation proceeds in ascending order, according to the **Order** field in the associated Proactive actions. As part of this process, the **Applies To** field is compared with the user visiting the page to determine if the action applies to this user.
5.  After Proactive Triggers identifies at least one rule and action that apply to the visiting user and the Delay Time has been met, a pop-up message appears directly on the web page. The contents of this message are configured by the admin for the matched action.
6.  If the user selects the pop-up message, the chat widget opens. If the matched action is of the type **Message that launches a virtual agent topic**, the chat widget also runs the topic configured in that action.

