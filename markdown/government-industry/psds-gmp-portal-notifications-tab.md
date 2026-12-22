---
title: Show the Notifications tab instead of the bell icon
description: Show the Notifications tab in the portal header menu and hide the bell, so users see their notifications in one place.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-gmp-portal-notifications-tab.html
release: brazil
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 2
keywords: [notifications tab, portal header menu, hide bell]
breadcrumb: [Award records in the portal, Grants Management portal, Grants Management Portal, Portals, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Show the Notifications tab instead of the bell icon

Show the Notifications tab in the portal header menu and hide the bell, so users see their notifications in one place.

## Before you begin

Role required: admin

## About this task

The portal header menu has a **Notifications** tab that stays hidden while the bell icon is available. To use the tab instead of the bell, show the tab and hide the bell icon. Use one or the other, so that users don't see the same item twice.

## Procedure

1.  Navigate to **Service Portal** &gt; **Menus** &gt; **Grant Proposal Header Menu**.

2.  In **Menu Items**, open **Notifications**, and remove the last check from the **Condition** field.

    The condition before the change:

    ```
    gs.getSession().isLoggedIn() && $sp.getPortalRecord().getValue('url_suffix') == 'gmp' && !new GlidePluginManager().isActive('sn_ex_sp_notifs')
    ```

    The condition after the change:

    ```
    gs.getSession().isLoggedIn() && $sp.getPortalRecord().getValue('url_suffix') == 'gmp'
    ```

3.  Hide the bell icon.

    -   If you use the Public Sector Coral Header, enter `sn_ex_sp_notifs_portal_notification_config.list` in the filter navigator, open **Grants Management Notifications**, and clear **Enable bell icon**. The header hides the bell without a code change.
    -   If you use your own header, don't add the bell icon, or remove the code for the notifications bell icon from the header's HTML template. See [Add the notifications bell icon to a custom portal header](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-custom-header-bell.md).

## Result

Users see the **Notifications** tab and not the notifications bell icon.

**Note:** The tab lists only cases that are resolved or awaiting information, publications, approvals, consultation requests, and tasks awaiting information. Result letters, award activation, milestone and disbursement updates, and the Sign and submit notifications appear only in the bell icon.

Changing the menu item makes it a customized record. Later upgrades skip a customized record, so your condition is retained.

**Related topics**  


[View notifications in the portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-view-notifications.md)

[Add the notifications bell icon to a custom portal header](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-custom-header-bell.md)

