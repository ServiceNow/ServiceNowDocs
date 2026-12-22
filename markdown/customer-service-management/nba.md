---
title: Configuring Recommended Actions
description: Use the Recommended Actions application to display relevant actions to agents based on a context of a record or enable agents to perform an AI search to find relevant resources. Agents can quickly and easily take action to help customers and resolve their issues.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/customer-service-management/nba.html
release: australia
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 5
breadcrumb: [Implement Intelligence, Configure, Customer Service Management]
---

# Configuring Recommended Actions

Use the Recommended Actions application to display relevant actions to agents based on a context of a recordor enable agents to perform an AI search to find relevant resources. Agents can quickly and easily take action to help customers and resolve their issues.

\[Omitted image "ra-actions-overview-2.png"\] Alt text: Recommended actions and Search tabs in the contextual side panel in CSM Configurable Workspace

With Recommended Actions:

-   Provide agents with optimal action in a context of a record.
-   Enable agents to focus their attention to the critical call-to-action.
-   Allow agents to take an action in a contextual side panel or in a subtab.
-   Enable agents to troubleshoot and provide a resolution to customers.
-   Rank actions that agents can take based on a configurable logic.
-   Recommend a value for a field on a form.
-   Enable agents to use AI search to find the most relevant resources.

## Example scenarios for implementing Recommended Actions

Use Recommended Actions to provide the following recommendations:

-   Apply resolution from a solved case: Recommend agents to apply resolution from a similar solved case and then close the case.
-   Reassign case: Recommend a field value for the Assignment group field so that the case is assigned to the relevant team.
-   View and attach article: Recommend a Knowledge article relevant to the customer issue so that agents can view and attach the article to the current case.
-   Review a refund request. Recommend a decision tree for agents to work through to determine if the customer is eligible for a refund.

For end-to-end configurations of Recommended Actions for specific scenarios, see [Example configurations of recommended actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/recommended-actions-use-case.md).

## Action types for Recommended Actions

With the Recommended Actions application, you can create the following types of actions for agents to take. For more information, see [Recommended Actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/configure-nba.md).

<table id="table_nxk_y1t_c5b"><thead><tr><th>

Action type

</th><th>

Description

</th></tr></thead><tbody><tr><td>

**Guidance**

</td><td>

An action that an agent can take or information they can share. For example, guidance can recommend that an agent can attach a knowledge article in comment, work note, or mail of a case or create a work order.

</td></tr><tr><td>

**Guided decision tree**

</td><td>

A guided flow to follow. A decision tree is a multi-step process that includes a series of questions and answers and results in guidance.**Important:** The Guided Decisions Experience \[com.snc.guided\_decisions\_playbook\_experience\] plugin is planned for deprecation in the Denmark release. For more information, see the [Guided Decisions Experience Deprecation: Migrating Guided Decision Trees to Guided Decision Playbooks](https://support.servicenow.com/kb?sys_kb_id=4c606e1847030f1c3b05ff48436d434d&id=kb_article_view) KB article.

</td></tr><tr><td>

**Field recommendation**

</td><td>

A recommended value to use for a field. For example, this type of action can recommend the assignment group based on the text in the case short description.

</td></tr><tr><td>

**Playbooks**

</td><td>

An interactive workflow that guides agents through a series of steps to make decisions and resolve issues.

</td></tr></tbody>
</table>![Action types for Recommended Actions: guidance, field recommendation, guided decision tree, and playbook](../image/ra-csm-action-types.svg)

## AI search

Agents can enter their queries in the search bar to access AI-powered search results. The most relevant answers for the search query appear as genius result cards. Agents can take the actions from the search cards directly to resolve an issue. For more information, see [AI search in Recommended Actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/ra-csm-ai-search.md).

-   **Benefits of AI search integration with Recommended Actions**
    -   Unified search and recommendations: This integration combines AI-driven search capabilities with proactive recommendations, providing a unified toolset for agents.
    -   Contextual intelligence: The system leverages contextual data to deliver highly relevant search results and recommendations tailored to each case.
    -   Proactive recommendations: Agents receive actionable suggestions to accelerate case resolution, based on real-time case context.
    -   Seamless workflow: The integration streamlines the user workflow by providing access to search and recommendations within a single interface.

## Using Recommended Actions

Agents can access recommended actions in a workspace such as CSM Configurable Workspace by selecting the Recommended Actions icon \(\[Omitted image "nba-icon.png"\] Alt text: Recommended Actions icon\) in the contextual side panel. For more information, see [Using the Recommended Actions application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/ra-csm-using-recommended-actions.md).

## Request apps from the ServiceNow Store

Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

## Additional resources

-   Learn more about what's new and changed, see the .
-   Log in to your ServiceNow® account and find additional information about implementing and deploying Recommended Actions features at [Best Practices Library](https://learning.servicenow.com/nowcreate).
-   Access real-time courses, self-paced training, and career resources at [ServiceNow University](https://learning.servicenow.com/lxp?id=learning_course_prev&course_id=94d7ead147e4fd102a090dcbd36d43c7&s=1&ssa=3)
-   Find useful resources related to your role and explore best practices at the [ServiceNow Impact](https://www.servicenow.com/success.html).
-   Connect with other Customer Service Management users at [Now Community](https://www.servicenow.com/community/csm/ct-p/customer-service-management).

