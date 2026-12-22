---
title: Activate Service Exchange FDS for consumer
description: Activate the Service Exchange Foundation Data Sync plugin \(sn\_fds\_con\) for consumer if you have the admin role.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/service-exchange/se-fds-plugin-act-cons.html
release: brazil
product: Service Exchange
classification: service-exchange
topic_type: task
last_updated: "2026-10-02"
reading_time_minutes: 1
breadcrumb: [Configure for consumers, Service Exchange for Consumers, Service Exchange]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Activate Service Exchange FDS for consumer

Activate the Service Exchange Foundation Data Sync plugin \(sn\_fds\_con\) for consumer if you have the admin role.

## Before you begin

Ensure that the application and all of its associated ServiceNow Store applications have valid ServiceNow entitlements. For more information, see [Get entitlement for a ServiceNow product or application](https://store.servicenow.com/$appstore.do#!/store/help?article=KB0030186).

When you install Foundation Data Sync for Consumers, Foundation Data Sync plugin \(sn\_fds\) is installed automatically.

Verify the Security Center plugin \(sn\_vsc\) is upgraded to the version 3.2.x or above to avoid any operational issues with FDS.

Role required: admin

## About this task

## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

2.  Find the Foundation Data Sync for Consumers application \(sn\_fds\_con\) using the filter criteria and search bar.

    You can search for the application by its name or ID. If you can't find the application, you may have to request it from the ServiceNow Store.

    Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

3.  In the Application installation dialog box, review the application dependencies.

    All dependent plugins and applications that are included, or must be installed are listed in the dialog box.

4.  If demo data is available and you want to install it, select **Load demo data**.

    Demo data comprises sample records that describe application features for common use cases. Load demo data when you first install the application on a development or test instance.

    **Important:** If you don't load the demo data during installation, it's unavailable to load later.

5.  Select **Install**.


