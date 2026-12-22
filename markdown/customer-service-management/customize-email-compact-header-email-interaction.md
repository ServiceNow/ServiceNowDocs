---
title: Customize an email compact header for an email interaction
description: Customize an email compact header within the UI Builder to view information such as the email subject, sender, and receiver in a compact format.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/customize-email-compact-header-email-interaction.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Customize the email interaction experience, Configure the agent experience for email interactions, Email Interaction, Configure Email, Configure omnichannel, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Customize an email compact header for an email interaction

Customize an email compact header within the UI Builder to view information such as the email subject, sender, and receiver in a compact format.

## Before you begin

A duplicate variant must be configured by an administrator. If the duplicate variant isn’t configured, you can't enable the email compact header. For more information, see [Customize the email interaction experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/customize-email-interaction-experience.md).

Role required: admin

## About this task

For more information on UI Builder, see [UI Builder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder-overview.md).

**Note:** By default, **Show Email Compact Header** is enabled for Email Interaction for CSM.

## Procedure

1.  Navigate to **All** &gt; **Now Experience Framework** &gt; **UI Builder**.

2.  On the UI Builder page, select **Experiences** tab.

3.  On the Experiences page, search and select **CSM/FSM Configurable Workspace**.

4.  Navigate to **Pages and variants** &gt; **Record** &gt; **Email Interaction Page**.

    **Note:** The Email Interaction Page variant is the newly created variant.

5.  Select **Editor**.

6.  In the Content section, search and select **Activity Stream 1**.

7.  In the Activity Stream 1 panel, navigate to **Configure** &gt; **Display**

    **Note:** If a message appears about the application scope, select **here** to be able to edit the record.

8.  Turn on the **Show Email Compact Header** toggle switch.

9.  Select **Save**.


## Result

You can view information such as the email subject, sender, and receiver in a compact format within the activity stream.

