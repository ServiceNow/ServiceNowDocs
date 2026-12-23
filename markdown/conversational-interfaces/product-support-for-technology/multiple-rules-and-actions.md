---
title: Multiple Proactive Triggers rules and actions
description: The Proactive Triggers feature uses rules and actions to trigger context-specific Virtual Agent conversations with end users on the web client.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/conversational-interfaces/product-support-for-technology/multiple-rules-and-actions.html
release: zurich
product: Product Support for Technology
classification: product-support-for-technology
topic_type: concept
last_updated: "2025-07-31"
reading_time_minutes: 1
breadcrumb: [Configuring Proactive Triggers, Proactive Triggers, Manage people and work, Conversational Interfaces]
category: translation-type:source
---

# Multiple Proactive Triggers rules and actions

The Proactive Triggers feature uses rules and actions to trigger context-specific Virtual Agent conversations with end users on the web client.

An admin enables the [Proactive Triggers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/product-support-for-technology/enable-proactive-triggers.md) feature.

An admin then creates rules and defines actions that are triggered by those rules. Admins can create multiple rules and actions. They also specify the end user that the rules and actions apply to.

Multiple rules can be defined with the same trigger type references \(for example, catalog item, knowledge, portal home, URL\) as long as the **Order** and **Delay time** settings are different. Multiple rules defined on the same trigger type references let you layer messages based on how long the end user is on the page.

A rule can include more than one action, but ensure that you apply the action to different users in the **Applies to** fields.

If you have errors when you create a rule, check the following fields to see if there's a conflict:

**Tip:** The error message that appears includes a link that you can select to help you identify the conflicts.

\[Omitted image "conflict-error-message-link.png"\] Alt text: Error message link.

-   **Trigger type**
-   **Delay time**
-   **Order**

It may be necessary to clear the rule's history for the rule to function as anticipated. When you set your rule's **Frequency** field to **Once per user** and you want to run the rule again, you must clear the history. Clearing the history lets you apply the rule again for that user. To clear the rule's history, select **Clear History** on the rule's Proactive Rule form. After the history clears, an admin must reactivate the rule.

\[Omitted image "ci-proactive-triggers-new-rule-button.png"\] Alt text: Clear History.

**Related topics**  


[Manage Proactive Triggers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/product-support-for-technology/manage-proactive-triggers-2.md)

