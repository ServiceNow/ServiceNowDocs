---
title: Configuring the Recommended Actions application
description: As an nba author \(sn\_nb\_action.next\_best\_action\_author\), configure the Recommended Actions application to display relevant actions to your agents based on a record context.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/configure-recommended-actions.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Recommended Actions configuration, Implement Intelligence, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configuring the Recommended Actions application

As an nba author \(sn\_nb\_action.next\_best\_action\_author\), configure the Recommended Actions application to display relevant actions to your agents based on a record context.

## Recommended actions

You can configure recommended actions by following these steps.

<table id="table_jm3_lm4_15b"><thead><tr><th>

Step number

</th><th>

Step

</th><th>

Description

</th></tr></thead><tbody><tr><td>

1

</td><td>

[Create a context](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/ra-csm-contexts-create.md)

</td><td>

A context enables agents to see recommendations for records from a specific table, such as the Case table.

</td></tr><tr><td>

2

</td><td>

\(Optional\) [Create a context input](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/ra-csm-create-context-inputs.md)

</td><td>

A context input enables you to associate entities beyond just the context table with a context ensuring that recommendations are updated dynamically as the context evolves.**Note:** This step is not mandatory.

</td></tr><tr><td>

3

</td><td>

[Create a rule for a context](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/ra-csm-rules-create.md)

</td><td>

A rule is a set of conditions that applies to a context and determines when a recommended action appears.

 When you create a rule:

-   Select conditions that apply to the context table.
-   Select the roles that have access to the recommended actions.

**Note:** New rules can only be created from within a context.

</td></tr><tr><td>

4

</td><td>

[Create a recommendation for a rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/ra-csm-recommendations-create.md)

</td><td>

A recommendation is a way to suggest an action to an agent.

 Create a recommendation by selecting one of the recommendation types available on the New Recommendation screen:

-   Guidance
-   Guided decision tree
-   Field recommendation
-   Playbook

**Note:** New recommendations can only be created from within a rule.

</td></tr><tr><td>

5

</td><td>

[Configure the Recommended Actions component in UIB](https://developer.servicenow.com/dev.do#!/reference/next-experience/components?&query=&order_by=nameAsc&limit=120&offset=0&categories[]=uib_component&categories[]=uib_macroponent-component&categories[]=uib_facades).

</td><td>

Configure the Recommended Actions component for the record pages in UI Builder.

</td></tr></tbody>
</table>## Action types

With the Recommended Actions application, you can create the following types of actions for agents to take.

<table id="table_nxk_y1t_c5b"><thead><tr><th>

Action type

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Guidance

</td><td>

An action that an agent can take or information that they can share. For example, a guidance can recommend that an agent can view and attach a knowledge article to a case or create a work order.

</td></tr><tr><td>

Guided decision tree

</td><td>

A guided flow to follow. A decision tree is a multi-step process that includes a series of questions and answers and results in guidance.**Important:** The Guided Decisions Experience \[com.snc.guided\_decisions\_playbook\_experience\] plugin is planned for deprecation in the Denmark release. For more information, see the [Guided Decisions Experience Deprecation: Migrating Guided Decision Trees to Guided Decision Playbooks](https://support.servicenow.com/kb?sys_kb_id=4c606e1847030f1c3b05ff48436d434d&id=kb_article_view) KB article.

</td></tr><tr><td>

Field recommendation

</td><td>

A recommended value to use for a field. For example, this type of action can recommend the assignment group based on the text in the case short description.

</td></tr><tr><td>

Playbook

</td><td>

An interactive, step-by-step guided workflow that helps agents make decisions and resolve issues. Playbooks appear as action cards in the Recommended Actions panel and can be launched inline without switching applications. For more information, see [Playbooks in Recommended Actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/ra-playbooks.md).

</td></tr></tbody>
</table>For more information, see [Creating guidance in Recommended Actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/ra-csm-config-recommendations.md).

## Resource generators

Configure resource generators to provide information that you can use as inputs to actions such as guidances and field recommendations. Configuration of decision trees don’t require resource generators. For more information, see [Create a resource generator in Recommended Actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/ra-csm-resource-generators-create.md).

## Arbitration parameters

Configure arbitration parameters to determine the frequency of issues or the priority order of the recommended actions so that agents get the guidance that they must help resolve customer issues. For more information, see [Configure the arbitration parameters in Recommended Actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/configure-nba-arbitration-param.md).

