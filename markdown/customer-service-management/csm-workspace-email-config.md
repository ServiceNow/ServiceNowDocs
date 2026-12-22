---
title: CRM Workspace email
description: Create and send emails from record pages in CRM Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/csm-workspace-email-config.html
release: brazil
topic_type: concept
last_updated: "2026-11-19"
reading_time_minutes: 2
breadcrumb: [CRM Workspace features, CRM Workspace, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# CRM Workspace email

Create and send emails from record pages in CRM Workspace.

Record pages in CRM Workspace provide agents with different ways to create and send emails:

-   Select **Email** at the top of the activity stream to open the Compose Email component.
-   Select the More actions menu in the case activity bar and then select **Compose email** to open a draft email in a new tab.
-   Select an email address on a lookup card to open the email composer in a subtab.

## Email templates

The Email Templates tab in the contextual side panel provides access to available email templates. These templates contain default values for fields that agents can add to email messages. These default values can include:

-   The recipients \(email addresses in the **To**, **Cc**, and **Bcc** fields\)
-   The sender
-   The subject of the email
-   Text to include in the message body

Agents can use this feature to do the following:

-   View available email templates.
-   Select an email template to display the template details.
-   Apply the selected template to an email in the Compose panel.

For more information, see [Compose an email from an email template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/compose-email-from-email-template.md).

Users with the system administrator role can configure email templates by navigating to **All** &gt; **Email Client** &gt; **Email Client Templates** and selecting **New**. For more information, see [Create an email client template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_CreateAnEmailClientTemplate.md).

## Creating emails

Customer service agents can create emails from case records in the following ways:

-   By selecting **Email** at the top of the activity stream to open the Compose Email component.
-   By selecting the More actions \(\[Omitted image "agent-workspace-more-ui-actions-icon.jpg"\] Alt text: workspace more actions menu\) menu in the case activity bar and then selecting **Compose email** to open a draft email in a new tab.

When creating emails, agents can apply templates to add content to the draft emails, such as the subject line and message body. To apply a template:

1.  Select the Apply email templates icon \(\[Omitted image "csm-email-modeless-dialog-apply-template.png"\] Alt text: Compose email apply templates icon\) in the Compose email footer.

    The system displays a list of available templates. It does not display quick messages or response templates.

2.  Select a template from the list. You can also search for a specific template.

    The system adds the contents of the template to the body of the email.


**Note:** If no templates are available, the icon does not appear in the footer.

