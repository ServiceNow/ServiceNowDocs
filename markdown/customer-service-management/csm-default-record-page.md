---
title: CSM default record page
description: The CSM default record page provides case management features and functionality and enables agents to create, monitor, and resolve cases.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/csm-default-record-page.html
release: brazil
topic_type: concept
last_updated: "2026-11-10"
reading_time_minutes: 12
breadcrumb: [Record pages, Record pages and page templates, CRM Workspace, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# CSM default record page

The CSM default record page provides case management features and functionality and enables agents to create, monitor, and resolve cases.

The CSM default record page includes the basic structure for a record page, including record information, a communication interface, and suggestions for issue resolution. This page is also known as the standard record page.

\[Omitted image "csm-default-record-template.png"\] Alt text: The CSM default record page provides agents with an overview of case record details and the activity stream. It also provides access to multiple features in the contextual side panel.

The CSM default record page is included with the CRM Workspace experience.

## Activity stream component

The activity stream component on the CSM default record page displays a list of activities occurring on a case record. This list can be collapsed to provide a quick view of case activities or expanded to provide more detail about individual activities. For more information about this component, see [Activity stream component](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/csm-front-line-case-page.md).

## Action bar component

The action bar contains the actions available to users while working on case records. The specific actions are determined by factors such as the user role, case state, and other attributes.

-   **Create**: Create records such as work orders, incidents, and requests.
-   **Manage case**: Perform case management actions such as accepting a case or requesting information.
-   **Save**: Save changes to the case record.
-   **Follow**: Receive notifications when comments or work notes are added to the record.
-   **More Actions**: Perform additional actions such as following a case, proposing a major case, or reporting a knowledge gap.

The CSM default record page action bar includes the **Follow** action in the More Actions menu. Selecting this action enables you to receive notifications when comments or work notes are added to the record.

You receive notifications in the Notifications menu at the top of the page according to your notification preferences. You can select the notification to open the record that was updated. For more information, see the following topics:

-   [Configure Next Experience notification preferences](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/next-experience-notifications-preferences.md)
-   [Follow records in Next Experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/follow-records-in-next-experience.md)

When the **Follow** action is selected, the button toggles to **Unfollow**. To stop receiving notifications, select **Unfollow**.

## Contextual side panel component

The contextual side panel component includes different tools that agents can use to research and resolve customer issues. The contextual side panel in the CSM default record page includes the following tabs.

<table id="table_qk1_rcl_2lc"><thead><tr><th>

Tab

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Recommended Actions

</td><td>

The Recommended Actions tab is available as the first tab in the contextual side panel. It includes a set of base system recommendations, such as similar incidents and similar open incidents.

The Recommended Actions tab includes [AI search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/ra-csm-ai-search.md) functionality and Suggested Actions.-   **AI search** tab: Agents can use AI search to find relevant resources or resolutions for customer issues. The search feature displays an initial set of search results based on the text in the interaction short description. This initial set of results includes knowledge articles. Agents can also enter different search keywords and repeat the search. From the list of search results, agents can select a source to see search results of that type. For more information, see Search sources and guidance actions.

For all the other source types, the default guidance is supported. The default guidance for search results is a guidance that can be used for any search sources that don't have mapped guidances. For more information on default guidance, see [Default guidance for search results](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/ra-csm-guidances-default-guidance-search.md).

For more information, see the following topics:

    -   [Enable AI search in Recommended Actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/migrate-ra-agent-assist.md)
    -   [Use AI search in Recommended Actions to resolve cases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/nba-use-ai-search.md)
**Note:** Using Recommended Actions in the contextual side panel requires the [Recommended Actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/nba.md) for Service application \(sn\_cs\_nb\_action\) which is included with the CRM Workspace application.

-   **Suggested Actions** tab: This tab displays relevant actions to agents based on a context of a record or recommend a value for a field. For more information on how to configure contexts so that relevant recommendations are displayed for the agents, see [Recommended Actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/configure-nba.md).

</td></tr><tr><td>

Record Information

</td><td>

The Record Information tab includes the following information: record overview and SLAs.-   The **Overview** card displays relevant information about the record including account and contact, case priority, and state.
-   The Task SLA cards component displays cards with the record SLA information, including time remaining, the SLA state, and any breaches. For more information, see [Task SLA cards component](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/csm-record-page-sla-card-component.md).

</td></tr><tr><td>

Attachments

</td><td>

Provides access to case-related attachments. From this tab, agents can view, add, download, and delete attachments.

</td></tr><tr><td>

Templates

</td><td>

Provides access to available form templates which enable agents to automatically populate fields on new records. Agents can manually apply a template when creating a new record such as an incident or change.

</td></tr><tr><td>

Response Templates

</td><td>

Provides access to available response templates. These templates contain reusable messages that agents can copy to provide quick and consistent messages to customers.

</td></tr><tr><td>

Email Templates

</td><td>

Provides access to available email templates. These templates contain default values for fields that agents can add to email messages. These default values can include:-   The recipients \(email addresses in the To, Cc, and Bcc fields\)
-   The sender
-   The subject of the email
-   Text to include in the message body

</td></tr><tr><td>

Collaborate

</td><td>

Provides access to the Collaborate component, which enables agents to communicate with stakeholders and other users and gather information for case resolution. For more information, see [Collaborate component](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/csm-config-ws-collaborate-component.md).

</td></tr></tbody>
</table>The tabs that are available on the CSM default record page depend on the contextual side panel component configuration in UI Builder. For more information, see the following topics:

-   [Configure tabs in the contextual side panel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/config-csm-ws-side-panel-tabs2.md)
-   [Configure the Agent Assist and Response Template tabs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/config-csm-ws-agent-assist-table-configid.md)

## Thin compose modeless dialogs

The CSM default record page uses the thin compose modeless dialog feature, which incorporates modeless dialogs into the activity stream. This feature enables agents to initiate a comment, work note, or email in the activity stream and then open the text in a modeless dialog. For more information, see [Thin compose modeless dialogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/csm-front-line-case-page-modeless-dialogs.md).

## Record presence feature

The CSM default record page and the CSM Interaction record page include the record presence feature. This feature allows agents to see other users who are viewing the same record and enables easy collaboration.

The user presence component displays an icon in the form header that shows the user who is currently viewing the record. For three or more users, the component displays two icons plus a number that represents additional users.

-   Hover over an icon to see more information about a user.
-   Click the number icon to see more information about the additional users.

For more information about this feature, see [User presence](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/c_UserPresence.md).

## Email templates feature

The CSM default record page includes the Email Templates feature. CRM Workspace pages that use the CSM default record page include the Email Templates tab in the contextual side panel.

These templates contain default values for fields that agents can easily add to email messages in the Compose panel on case records. These default values can include:

-   The recipients \(email addresses in the To, Cc, and Bcc fields\)
-   The sender
-   The subject of the email
-   Text to include in the message body

Users with the system administrator role can configure email templates by navigating to **All** &gt; **Email Client** &gt; **Email Client Templates** and selecting **New**. For more information, see [Create an email client template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_CreateAnEmailClientTemplate.md).

Agents can use this feature to do the following:

-   View available email templates.
-   Select an email template to display the template details.
-   Apply the selected template to an email in the Compose panel.

For more information, see [Compose an email from an email template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/compose-email-from-email-template.md).

## Creating emails and applying email templates

Customer service agents can create emails from case records in the following ways:

-   By selecting **Email** at the top of the activity stream to open the Compose Email component.
-   By selecting the More actions \(\[Omitted image "agent-workspace-more-ui-actions-icon.jpg"\] Alt text: workspace more actions menu\) menu in the case activity bar and then selecting **Compose email** to open a draft email in a new tab.

When creating emails, agents can apply templates to add content to the draft emails, such as the subject line and message body. To apply a template:

1.  Select the Apply email templates icon \(\[Omitted image "csm-email-modeless-dialog-apply-template.png"\] Alt text: Compose email apply templates icon\) in the Compose email footer.

    The system displays a list of available templates. It does not display quick messages or response templates.

2.  Select a template from the list. You can also search for a specific template.

    The system adds the contents of the template to the body of the email.


**Note:** If no templates are available, the icon does not appear in the footer.

## Recommended Actions feature

The Recommended Actions tab is now available as the first tab in the contextual side panel and is enabled for Pro customers. By default, the Recommended Actions tab on the CSM default record page is designed to show on the base system Case table `(sn_customerservice_case)`. It includes a set of base system recommendations, such as similar incidents and similar open incidents.

**Note:** The Hide tab condition on the Recommended Actions tab in the Tab sidebar component matches the base system Case table name exactly. As a result, the tab doesn't appear for records from tables that extend the Case table. For more information, see [Recommended Actions tab not appearing on the CSM default record page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/ra-csm-enable-ra-variant-record-page.md).

The Recommended Actions tab includes [AI search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/ra-csm-ai-search.md) functionality and Suggested Actions.

-   [AI search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/ra-csm-ai-search.md) tab: Agents can use AI search to find relevant resources or resolutions for customer issues. The search feature displays an initial set of search results based on the text in the case short description. This initial set of results includes knowledge articles. Agents can also enter different search keywords and repeat the search. From the list of search results, agents can select a source to see search results of that type.

    The following table shows the actions that an agent can perform on search results:

<table id="table_mc2_njv_bfc"><thead><tr><th>

Source type

</th><th>

Guidance actions

</th></tr></thead><tbody><tr><td>

Knowledge base articles

</td><td>

-   Attach and add a link in email.
-   Attach and add a link in comment.
-   Add a link in work note.
-   Copy a link.
-   Read an article.
-   Mark an article as helpful.


</td></tr><tr><td>

Cases

</td><td>

-   Show or copy a resolution for resolved cases.
-   Link or open a case.


</td></tr><tr><td>

Incidents

</td><td>

-   Link an incident.
-   Open an incident.


</td></tr><tr><td>

Problems

</td><td>

-   Link a problem.
-   Open a problem.


</td></tr><tr><td>

Requests

</td><td>

-   Link a change request.
-   Open a change request.


</td></tr></tbody>
</table>    For all the other source types, default guidance is supported. The Default guidance for search results is a guidance that can be used for any search sources that don't have mapped guidances. For more information on default guidance, see [Default guidance for search results](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/ra-csm-guidances-default-guidance-search.md).

    For more information on how to avail the AI search feature in Recommended Actions, see [Enable AI search in Recommended Actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/migrate-ra-agent-assist.md).

    For more information, see [Use AI search in Recommended Actions to resolve cases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/nba-use-ai-search.md).

    **Note:** Using Recommended Actions in the contextual side panel requires the [Recommended Actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/nba.md) for Service application \(sn\_cs\_nb\_action\) which is included with the CRM Workspace application.

-   Suggested Actions tab: This tab displays relevant actions to agents based on a context of a record or recommend a value for a field. For more information on how to configure contexts to display relevant actions for the agent, see [Recommended Actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/configure-nba.md).

    The Suggested Actions tab is available in the base system for Pro customers and doesn’t require additional configuration. It becomes visible when the Task Intelligence plugin is installed. Non-Pro customers can enable the tab manually.

    -   Without the plugin, only the Search tab is visible on the Front-line case page.

    -   With the plugin installed, both Search and Suggested Actions tabs appear, and recommendations are shown under Suggested Actions.

    -   If the plugin is uninstalled, the Suggested Actions tab is no longer available.


## Editable record header field

Agents can edit the short description of a record directly from the record header field. For more information, see [Editable record headers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/crm-workspace-editable-headers.md).

## Collaborate component

The Collaborate component enables agents to communicate with stakeholders and other users and gather information for case resolution. This component is available on the CSM default record page in the contextual side panel. For more information, see [Collaborate component](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/csm-config-ws-collaborate-component.md).

