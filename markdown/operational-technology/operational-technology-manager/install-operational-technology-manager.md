---
title: Install Operational Technology Manager
description: Install the Operational Technology Manager application. It also installs related ServiceNow Store applications and plugins that aren't already installed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/operational-technology/operational-technology-manager/install-operational-technology-manager.html
release: brazil
product: Operational Technology Manager
classification: operational-technology-manager
topic_type: task
last_updated: "2026-12-11"
reading_time_minutes: 1
keywords: [install OTM]
breadcrumb: [Configure, Operational Technology Manager, Operational Technology]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Install Operational Technology Manager

Install the Operational Technology Manager application. It also installs related ServiceNow® Store applications and plugins that aren't already installed.

## Before you begin

The application and all of its associated ServiceNow Store applications must have valid ServiceNow entitlements. For more information, see [Get entitlement for a ServiceNow product or application](https://store.servicenow.com/$appstore.do#!/store/help?article=KB0030186).

**Note:** Your entitlements must include access to the Operational Technology Manager. For more information, see [Subscriptions for Operational Technology Management \(OTM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/otm-license-module.md).

Role required: admin

## About this task

The following items are installed with Operational Technology Manager:

-   Plugins
-   Store applications
-   Roles
-   Tables
-   Script includes

For more information about viewing components that are installed with Operational Technology Manager, see [Components installed with Operational Technology Manager](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/operational-technology-manager/components-installed-with-operational-technology-manager.md).

**Warning:** Avoid uninstalling updates or applications where possible. Uninstalling an application removes only that application, not its dependencies. If you must uninstall, contact Now Support for guidance first.

## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

2.  Find the Operational Technology Manager application using the filter criteria and search bar.

    You can search for the application by its name or ID. If you can't find the application, you might have to request it from the ServiceNow Store.

    Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

3.  In the Application installation dialog box, review the application dependencies.

    Dependent plugins and applications appear if they're installed with the application, are currently installed, or must be installed. If any plugins or applications require installation, you must install them before you can install Operational Technology Manager.

4.  Select **Install**.


**Parent Topic:**[Configuring the Operational Technology Manager](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/operational-technology-manager/configuring-operational-technology-manager.md)

