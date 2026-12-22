---
title: Add the notifications bell icon to a custom portal header
description: Add the portal notifications bell icon to your own portal header so that users can open, mark as read, or clear their notifications. Configure the notifications bell icon only if your portal uses a custom theme.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-gmp-portal-custom-header-bell.html
release: brazil
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 4
keywords: [notifications bell, custom header, portal notifications]
breadcrumb: [Award records in the portal, Grants Management portal, Grants Management Portal, Portals, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add the notifications bell icon to a custom portal header

Add the portal notifications bell icon to your own portal header so that users can open, mark as read, or clear their notifications. Configure the notifications bell icon only if your portal uses a custom theme.

## Before you begin

Role required: admin

The Notifications for Employee Center plugin \(`sn_ex_sp_notifs`\) is active.

## About this task

The notifications bell icon shows a user's portal notifications in one place, such as case updates, approvals, consultation requests, result letters, award activation, and milestone and disbursement updates. Users can open, mark as read, or clear each notification. The bell icon is part of the Public Sector Coral Header. If your portal uses your own theme and header, add the bell icon to your header.

## Procedure

1.  Navigate to **Service Portal** &gt; **Headers &amp; Footers**, or open your theme and select its **Header**.

2.  In the header's server script, add the following code at the start of the main function, right after `(function() {`.

    ```
    // Portal notifications bell (Notifications for Employee Center), as in the Public Sector Coral Header
    data.isNotificationsActive = new GlidePluginManager().isActive("sn_ex_sp_notifs") && gs.isLoggedIn();
    if (data.isNotificationsActive) {
        var notificationsUtil = new sn_ex_sp_notifs.PortalNotificationsUtil($sp.getPortalRecord().getUniqueValue());
        data.notificationConfig = notificationsUtil.getWidgetConfig();
        if (input && input.notificationAction) {
            var notificationId = /^[0-9a-f]{32}$/.test(input.notificationId || '') ? input.notificationId : '';
            if (input.notificationAction == 'read' && notificationId)
                notificationsUtil.updateReadStatus(notificationId, true);
            else if (input.notificationAction == 'clear' && notificationId)
                notificationsUtil.updateActiveStatus(notificationId, false);
            else if (input.notificationAction == 'read_all')
                notificationsUtil.markAllAsRead();
            data.notifications = notificationsUtil.getNotifications(null, 20, 0, false).map(function(notification) {
                notification.createdOnDisplay = new GlideDateTime(notification.createdOn).getDisplayValue();
                return notification;
            });
            data.notificationsCount = notificationsUtil.getNotificationsCount(data.notificationConfig.show_unread_count);
            return;
        }
        data.notificationsCount = notificationsUtil.getNotificationsCount(data.notificationConfig.show_unread_count);
    }
    ```

3.  In the header's client script, add the following code inside the controller function.

    Make sure that the controller has `$window` in its parameters, for example `function ($scope, $window, …)`. The code uses `c`. If your controller doesn't define `var c = this;`, add it first.

    ```
    c.notificationsList = [];
    c.notificationsLoading = false;
    c.loadNotifications = function(action, notification) {
        c.notificationsLoading = !action;
        c.server.get({
            notificationAction: action || 'list',
            notificationId: notification ? notification.sysId : ''
        }).then(function(response) {
            c.notificationsList = response.data.notifications || [];
            c.data.notificationsCount = response.data.notificationsCount;
            c.notificationsLoading = false;
        });
    };
    c.openNotification = function(notification, $event) {
        $event.preventDefault();
        c.server.get({
            notificationAction: 'read',
            notificationId: notification.sysId
        }).then(function() {
            if (notification.url)
                $window.location.href = notification.url;
        });
    };
    ```

4.  In the header's HTML template, add the following code where you want the bell icon to appear.

    The bell icon usually goes in the top-right navigation, next to the user menu. If your navigation is a `<ul>` element, wrap the code in `<li>` elements.

    ```
    <div ng-if="data.isNotificationsActive && data.notificationConfig.enable_bell_icon" class="main-header-item psds-notifications dropdown">
      <a href="javascript:void(0)" class="dropdown-toggle psds-notifications-bell" data-toggle="dropdown" aria-haspopup="true"
         ng-click="c.loadNotifications()" aria-label="${Notifications} {{data.notificationsCount > 0 ? '(' + data.notificationsCount + ')' : ''}}">
        <i class="fa fa-bell-o" aria-hidden="true"></i>
        <span ng-if="data.notificationsCount > 0 && data.notificationConfig.enable_badge_count" class="psds-notifications-badge">{{data.notificationsCount > 9 ? '9+' : data.notificationsCount}}</span>
        <span ng-if="data.notificationsCount > 0 && !data.notificationConfig.enable_badge_count" class="psds-notifications-dot"></span>
      </a>
      <div class="dropdown-menu dropdown-menu-right psds-notifications-tray" ng-click="$event.stopPropagation()">
        <div class="psds-notifications-header">
          <h2>${Notifications}</h2>
          <button type="button" class="btn btn-link" ng-if="data.notificationConfig.ga_mark_all_as_read && c.notificationsList.length" ng-click="c.loadNotifications('read_all')">${Mark all as read}</button>
        </div>
        <div class="psds-notifications-empty" ng-if="c.notificationsLoading">${Loading...}</div>
        <div class="psds-notifications-empty" ng-if="!c.notificationsLoading && !c.notificationsList.length">${You have no notifications}</div>
        <ul class="psds-notifications-list" ng-if="!c.notificationsLoading && c.notificationsList.length">
          <li ng-repeat="n in c.notificationsList track by n.sysId" ng-class="{'psds-unread': n.state != 'opened', 'psds-critical': n.isCritical}">
            <a href="{{n.url || 'javascript:void(0)'}}" class="psds-notifications-text" ng-click="c.openNotification(n, $event)">{{n.description}}</a>
            <div class="psds-notifications-meta">
              <span>{{n.createdOnDisplay}}</span>
              <button type="button" class="btn btn-link btn-xs" ng-if="data.notificationConfig.ca_mark_as_read && n.state != 'opened'" ng-click="c.loadNotifications('read', n)">${Mark as read}</button>
              <button type="button" class="btn btn-link btn-xs" ng-if="data.notificationConfig.ca_clear_notification" ng-click="c.loadNotifications('clear', n)">${Clear}</button>
            </div>
          </li>
        </ul>
      </div>
    </div>
    ```

5.  In the header's CSS, add the following code.

    The `@media` block lines up the bell icon with the other header items. If your header links use different spacing, adjust the `20px` padding.

    ```
    .psds-notifications { position: relative; display: inline-block; }
    .psds-notifications-bell { position: relative; display: inline-block; padding: 8px 12px; font-size: 18px; color: inherit; }
    .psds-notifications-badge { position: absolute; top: 0; right: 2px; min-width: 18px; height: 18px; padding: 0 5px; border-radius: 9px; background: #c7262e; color: #fff; font-size: 11px; line-height: 18px; text-align: center; }
    .psds-notifications-dot { position: absolute; top: 6px; right: 8px; width: 8px; height: 8px; border-radius: 50%; background: #c7262e; }
    .psds-notifications-tray { width: 360px; max-height: 480px; overflow-y: auto; padding: 0; }
    .psds-notifications-header { display: flex; align-items: center; justify-content: space-between; padding: 12px 16px; border-bottom: 1px solid #e6e8ea; }
    .psds-notifications-header h2 { margin: 0; font-size: 16px; }
    .psds-notifications-empty { padding: 16px; color: #6b7a83; }
    .psds-notifications-list { list-style: none; margin: 0; padding: 0; }
    .psds-notifications-list li { padding: 12px 16px; border-bottom: 1px solid #f0f2f3; }
    .psds-notifications-list li.psds-unread { background: #f4f9fd; }
    .psds-notifications-text { display: block; color: inherit; white-space: normal; }
    .psds-notifications-meta { display: flex; align-items: center; gap: 8px; margin-top: 4px; font-size: 12px; color: #6b7a83; }
    @media screen and (min-width: 768px) {
      .psds-notifications-bell { padding: 20px 12px; line-height: 20px; }
      .psds-notifications-badge { top: 10px; }
      .psds-notifications-dot { top: 18px; }
    }
    ```


## Result

The notifications bell icon appears in your header for users who are logged in. When a user selects the bell icon, the portal lists the user's notifications. The bell appears only when the notification configuration for the portal has **Enable bell icon** selected.

**Related topics**  


[View notifications in the portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-view-notifications.md)

[Add a custom notification to the portal bell](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-custom-bell-notification.md)

[Show the Notifications tab instead of the bell icon](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-notifications-tab.md)

