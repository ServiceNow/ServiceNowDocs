---
title: Create and deploy configuration rules conversationally
description: Create a configuration rule for a configurable product offering and deploy it to the CPQ Configurator by asking the CPQ advanced rules configurator AI agent in natural language.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/create-config-rule-product-catalog-agent.html
release: brazil
topic_type: task
last_updated: "2026-12-17"
reading_time_minutes: 3
keywords: [configuration rule, deploy, CPQ advanced rules configurator agent]
breadcrumb: [Creating product offerings, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create and deploy configuration rules conversationally

Create a configuration rule for a configurable product offering and deploy it to the CPQ Configurator by asking the CPQ advanced rules configurator AI agent in natural language.

## Before you begin

-   The Product Catalog Management AI application \(sn\_prd\_pm\_ai\) is installed, and your administrator has configured the connection to the CPQ Configurator.
-   The product offering is configurable and has a configurator blueprint.

Role required: sn\_prd\_pm.product\_catalog\_manager or sn\_prd\_pm.product\_catalog\_admin, and now\_assist\_panel\_user

## About this task

Type each request in the message box of the ServiceNow Otto panel, and select the send icon. You don't need to select an agent. The Product Catalog Management workflow sends your request to the CPQ advanced rules configurator agent.

The following table lists sample prompts for the tasks the CPQ advanced rules configurator AI agent can perform.

|Task|Sample prompt|
|----|-------------|
|Hide a field when a condition is true|Create a rule called Hide WiFi that hides Has WiFi when Mobile plan equals S or Mobile plan equals M.|
|Create an inactive rule|Create a rule called Exclude small that excludes S from Mobile plan. Make it inactive.|
|Allow only some options|Create a rule called Only large that allows only L and XL on Mobile plan.|
|Set a value and make it read-only|Create a rule called Default plan that sets Mobile plan to M and makes it read-only.|
|Edit a rule|Edit the rule Exclude small and make it active.|

## Procedure

1.  In the workspace header, select the ServiceNow Otto icon.

2.  Start a new conversation by selecting the new conversation icon.

3.  Ask the agent to create a rule for the product offering, and give it the rule name, when the rule applies, and its actions.

    |Detail|What to include|
    |------|---------------|
    |Name|A name that no other rule uses.|
    |When|Always, or conditions such as a field that equals an option. Combine conditions with or.|
    |Actions|Set a field to a value and let the user change it or make it read-only, exclude an option from a field, allow only some options, or hide a field.|
    |Status|Optional. To create the rule as inactive, ask the agent to make it inactive.|

    You can give several actions in one request, for example `Create a rule called Default color. Always set Color to Blue and let the user change it. Exclude Red from Color.`

    The agent shows a summary of the rule with its name, description, status, when it applies, and a table of its actions.

    -   If the agent replies `More than one record matches. Choose one from the list.`, select the correct item from the list.
    -   If the agent replies `A rule called xyz already exists.`, give the rule a new name.
    -   If the agent replies `xyz isn't an option on abc`, use the full name of the option, as it appears in CPQ Administration.
4.  Review the summary, and select **Yes** to create the rule.

    To change the rule before you approve it, ask the agent, for example `Make it inactive` or `Add another condition`.

    A value that the rule sets isn't cleared when its conditions stop matching.

    The agent confirms that the rule was created and offers to deploy it.

5.  Ask the agent to deploy the configuration of the product offering.

    The agent asks you to confirm that the latest changes will go live.

    -   If the agent replies `More than one record matches. Choose one from the list.`, select the correct offering from the list.
    -   If the agent replies that the configuration of the offering isn't ready yet, the offering has no configurator blueprint. Use a configurable offering.
6.  Select **Yes** to deploy.

    The agent confirms that the configuration is deployed. If the reply says that the deployment is still in progress, wait for a few minutes and ask the agent to check the deployment again.


## Result

The rule is live in the CPQ Configurator. When you configure the offering, the configurator applies the rule's default values and exclusions.

If the Product Catalog Management workflow doesn't reply, or replies that it can't help, ask your administrator to make sure that the workflow and its AI agents are active, and that you have the required role.

If the agent can't create the rule or deploy the configuration, the connection details for the CPQ Configurator might be wrong or expired. Ask your administrator to update the host and API key.

**Parent Topic:**[Creating product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/creating-product-offerings.md)

