---
title: Deactivating automatic synchronization with the ServiceNow Store
description: By default, the Application Manager in hosted ServiceNow AI Platform instances syncs automatically with available applications and updates from the ServiceNow Store. Automatic synchronization can be deactivated so you can receive updates only when you choose to.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/application-manager/turning-autosync-off-app-mgr.html
release: brazil
product: Application Manager
classification: application-manager
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, Application Manager, Administering applications, Get started, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Deactivating automatic synchronization with the ServiceNow Store

By default, the Application Manager in hosted ServiceNow AI Platform instances syncs automatically with available applications and updates from the ServiceNow Store. Automatic synchronization can be deactivated so you can receive updates only when you choose to.

Automatic syncing with the ServiceNow Store can be deactivated by taking the instance offline. If you take the instance offline, you can use the **Sync now** button in the Application Manager to sync the Available for you page with the ServiceNow Store.

To take the instance offline, contact [Customer Service and Support](https://support.servicenow.com/now) and request that the `sn_appclient.app.install.offline` system property be set to `true`.

**Parent Topic:**[Configuring Application Manager](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/application-manager/configuring-app-manager.md)

