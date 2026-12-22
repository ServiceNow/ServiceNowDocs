---
title: Multiple Proactive Triggers rules and actions
description: The Proactive Triggers feature uses rules and actions to trigger context-specific Virtual Agent conversations with end users on the web client.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/conversational-interfaces/product-support-for-technology/multiple-rules-and-actions.html
release: brazil
product: Product Support for Technology
classification: product-support-for-technology
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, Proactive Triggers, Manage people and work, Conversational Interfaces]
category: translation-type:source
solution_area: Platform
solution_area_id: SOLU014
---

# Multiple Proactive Triggers rules and actions

The Proactive Triggers feature uses rules and actions to trigger context-specific Virtual Agent conversations with end users on the web client.

An admin enables the [Proactive Triggers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/product-support-for-technology/enable-proactive-triggers.md) feature.

An admin then creates rules and defines actions that are triggered by those rules. Admins can create multiple rules and actions. They also specify the end user that the rules and actions apply to.

Multiple rules can be defined with the same trigger type references \(for example, catalog item, knowledge, portal home, URL\) as long as the **Order** and **Delay time** settings are different. Multiple rules defined on the same trigger type references let you layer messages based on how long the end user is on the page.

A rule can include more than one action, but each action must apply to different users in the **Applies to** field.

If you have errors when you create a rule, check the following fields to see if there's a conflict:

-   **Trigger type**
-   **Delay time**
-   **Order**

**Tip:**

The error message that appears includes a link that you can select to help you identify the conflicts.

\[Omitted image "conflict-error-message-link.png"\] Alt text: Rule conflict error message that includes a link to the conflicting rules.

You might need to clear the rule's history for the rule to run as expected. When you set your rule's **Frequency** field to **Once per user** and the rule must run again for that user, you must clear the history. Clearing the history lets you apply the rule again for that user. To clear the rule's history, select **Clear History** on the rule's Proactive Rule form. After the history clears, an admin must reactivate the rule.

\[Omitted image "ci-proactive-triggers-new-rule-button.png"\] Alt text: Clear History button on the Proactive Rule form.

**Related topics**  


[Monitoring Proactive Triggers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/product-support-for-technology/manage-proactive-triggers-2.md)

