---
title: Configure the smart documents skill
description: The smart documents skill is off by default on all the tables. Configure it to customize access control, specify which tables use it, or adjust display preferences to get document insights through conversational interactions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/configure-skill-smart-documents.html
release: brazil
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 2
breadcrumb: [Configure, ServiceNow Otto in Document Management, Manage content capabilities, Extend ServiceNow AI Platform capabilities]
---

# Configure the smart documents skill

The smart documents skill is off by default on all the tables. Configure it to customize access control, specify which tables use it, or adjust display preferences to get document insights through conversational interactions.

## Before you begin

-   Set up the Documents component \(Document Management and Document Viewer\) on the table where users open documents. The smart documents skill works only in the Document Viewer.

-   Set the **glide.ui.seismic.attachment.dialog.renderInAppShell** system property to `True`. For more information, see [System property for Smart Documents skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/system-property-smart-documents.md).

-   Activate the ServiceNow Otto panel. Until the panel is active, the **Ask ServiceNow Otto** button won't display. See [Activate the ServiceNow Otto panel standard chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/activate-now-assist-panel.md) or [Activate ServiceNow Otto panel enhanced chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-panel-enhanced-activate.md).


**Note:** Starting with Zurich Patch 11 and Australia Patch 4, the smart documents skill is off by default for all tables. For earlier versions, see [Activate the smart documents skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/activate-smart-documents.md).

Roles required: sn\_nowassist\_admin.nsa\_admin and now\_assist\_panel\_user

## About this task

The smart documents skill supports documents up to 10 MB and 200 pages.

## Procedure

1.  Navigate to **All** &gt; **AI Admin Hub** &gt; **Skills**.

2.  In the workflow list, select **Platform**.

3.  In the AI skills for Platform, locate the **Smart Documents** skill.

    **Note:** The smart documents skill is off by default. Configure it to specify which tables should have the feature, manage user access, or customize display settings.

4.  Select options icon \[Omitted image "icon-um-more-options-vertical.png"\] Alt text:.

5.  Select **Edit**.

6.  In the Define Availability section, specify the tables where you want the smart documents skill to be enabled.

    **Note:** If you leave this section empty, the skill remains off. If you specify particular tables, the skill is enabled only on those tables.

7.  Select **Save and continue** to go to the next step in the guided setup.

    A guided setup leads you through the configuration of the general details, input, prompt, availability, display, review, and activation of the customized skill.

8.  In the Define access section, select the roles that have access to this skill in the **User access - Access Control List \(ACL\)** section.

9.  Select **Save and continue** to go to the next step in the guided setup.

10. In the Select Display section, use the toggle for in product display.

11. Select **Save and continue**.

12. Review your selection and select **Done**.

    Your changes are applied. The smart documents skill is enabled only on the tables you specified. The **Ask ServiceNow Otto** button displays according to your display preferences and role-based access settings.


