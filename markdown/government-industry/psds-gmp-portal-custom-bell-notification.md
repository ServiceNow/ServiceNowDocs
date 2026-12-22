---
title: Add a custom notification to the portal bell
description: Create the event, business rule, notification, and portal content configuration that add your own notification to the portal’s notification bell icon.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-gmp-portal-custom-bell-notification.html
release: brazil
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 3
keywords: [custom notification, bell notification, content configuration]
breadcrumb: [Award records in the portal, Grants Management portal, Grants Management Portal, Portals, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add a custom notification to the portal bell

Create the event, business rule, notification, and portal content configuration that add your own notification to the portal’s notification bell icon.

## Before you begin

Role required: admin

The portal header shows the notifications bell icon. See [Add the notifications bell icon to a custom portal header](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-custom-header-bell.md).

## About this task

The notification has four parts: an event, a business rule that fires the event, a notification, and a portal content configuration that sets the text and link. This example shows a notification for an applicant who is the contact on a proposal. When the proposal changes state, the notification shows the message `Your proposal GPR0001041 has been updated.` Selecting the message opens the proposal.

Create the records in your own application scope and use your scope prefix in place of `x_acme`.

## Procedure

1.  Navigate to **System Policy** &gt; **Events** &gt; **Registry**, select **New**, and register the event.

    |Field|Value|
    |-----|-----|
    |**Event name**|`x_acme.proposal.updated` \(40 characters at most\)|
    |**Triggered by**|Event|
    |**Description**|Bell notification when a proposal changes state|
    |**Name**|Required. Name that identifies the request.|

2.  Navigate to **System Definition** &gt; **Business Rules**, select **New**, and create a business rule that fires the event.

    |Field|Value|
    |-----|-----|
    |**Name**|Queue Proposal Updated Event|
    |**Table**|`sn_gsm_grants_mgmt_case`|
    |**Advanced**|Selected|
    |**When**|**after**, with **Update** selected|
    |**Filter conditions**|State changes, and Contact is not empty|

    In the **Script** field, enter the following code. The event parameter `parm1` is the recipient. The notification delivers only to users in the `sys_user` table, and the contact is one.

    ```
    (function executeRule(current, previous /*null when async*/) {
        // parm1 is the recipient. The bell only delivers to users (sys_user), and the contact is one.
        gs.eventQueue('x_acme.proposal.updated', current, current.getValue('contact'), '');
    })(current, previous);
    ```

3.  In the filter navigator, enter sys\_notification.list, select **New**, and create the notification.

    |Field|Value|
    |-----|-----|
    |**Name**|Proposal Updated Portal Notification|
    |**Table**|`sn_gsm_grants_mgmt_case`|
    |**Event name**|`x_acme.proposal.updated`|
    |**Event parm 1 contains recipient**|Selected|
    |**Send to event creator**|Selected|

    The notification takes its text from the portal content configuration in the next step.

4.  In the filter navigator, enter `sn_ex_sp_notifs_portal_notification_content_config.list`, select **New**, and set the text and link of the notification.

    |Field|Value|
    |-----|-----|
    |**Name**|Proposal Updated|
    |**Notification**|Proposal Updated Portal Notification|
    |**Portals**|Grants Management Portal|
    |**Advanced**|Cleared|
    |**Content template**|`Your proposal {0} has been updated.`|
    |**Content params**|`${number}`|
    |**Action URL**|`/gmp?id=csm_ticket&table=sn_gsm_grants_mgmt_case&sys_id=${sys_id}`|
    |**Icon** and **Icon background**|`flag` and `#0B6ACB` \(optional\)|

    -   `{0}` in the template is replaced by the first content parameter.
    -   `${number}` and `${sys_id}` read fields of the proposal record.
    -   To translate the text, add a message record \(`sys_ui_message`\) whose **Key** is the template text and whose **Message** is the translation in that language.
5.  Test the notification.

    1.  As a grant program manager, change the state of a proposal whose contact is an applicant.
    2.  Log in to the portal as that applicant.

## Result

The notification shows `Your proposal <number> has been updated.` Selecting the message opens the proposal.

**Related topics**  


[Add the notifications bell icon to a custom portal header](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-custom-header-bell.md)

[View notifications in the portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-view-notifications.md)

[Award management notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-notifications-ref.md)

