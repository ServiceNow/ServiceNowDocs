---
title: Install Partner Relationship Management
description: Install Partner Relationship Management \(sn\_prm\) to enable enterprises and channel partners to manage the complete partner sales life cycle, from deal registration through order fulfillment.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/install-partner-relationship-management.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 3
breadcrumb: [Partner Relationship Management, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Install Partner Relationship Management

Install Partner Relationship Management \(sn\_prm\) to enable enterprises and channel partners to manage the complete partner sales life cycle, from deal registration through order fulfillment.

## Before you begin

-   Ensure that the application and all of its associated ServiceNow Store applications have valid ServiceNow entitlements. For more information, see [Get entitlement for a ServiceNow product or application](https://store.servicenow.com/$appstore.do#!/store/help?article=KB0030186).
-   Business Location \(sn\_bus\_loc\) and its dependent applications must be available for installation. They are installed with Partner Relationship Management \(sn\_prm\).
-   The Partner Relationship Management listing in the ServiceNow Store has been reviewed for information on dependencies and release compatibility.

Role required: admin

## About this task

Install Partner Relationship Management \(sn\_prm\) using the Application Manager. The sales applications are optional. Install them only if you need sales functionality for your partners.

**Note:** Installing Partner Relationship Management also installs Business Location \(sn\_bus\_loc\). Dependent plugins and applications are listed in the Review Installation Details dialog box. Any dependencies that require installation must be installed before proceeding.

-   Quote Management for Channel Partners \(sn\_prm\_qm\)
-   Order Management for Channel Partners \(sn\_prm\_orm\)
-   Opportunity Management for Channel Partners \(sn\_prm\_opptym\)

The following items are installed with the Partner Relationship Management plugin \(sn\_prm\):

-   Plugins
-   Store applications
-   Roles
-   Tables

For more information, see [Roles and components installed with Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/roles-and-components-of-partner-relationship-management.md).

## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

2.  Find Partner Relationship Management \(sn\_prm\) using the filter criteria and search bar.

    You can search by application name or ID. If you cannot find the application, request it from the ServiceNow Store.

    A list of available versions appears.

3.  Select a version from the list, then select **Install**.

4.  In the **Review Installation Details** dialog box, review the dependent plugins and applications.

    If any dependencies require installation, install them before installing the application. If prompted, follow the links to the ServiceNow Store to get any additional entitlements for dependencies.

5.  If demo data is available and you want to install it, select the **Load demo data** check box, then select **Install**.

    Demo data are sample records that describe application features for common use cases. Load demo data when you first install the application on a development or test instance.

    **Warning:** If you don't load the demo data during installation, it's unavailable to load later. If the **Load Demo Data** option isn't available but you want demo data, load it after installing Partner Relationship Management.

6.  Select **Install**.

7.  If you need sales functionality, repeat steps 2–6 for each optional application: Quote Management \(sn\_prm\_qm\), Order Management \(sn\_prm\_orm\), or Opportunity Management for Channel Partners \(sn\_prm\_opptym\).


## What to do next

After installing Partner Relationship Management, complete the following configuration tasks:

-   To set up partner programs, segments, and role-based access, see [Configuring Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-prm.md).
-   To set up the deal registration workflow, approval rules, and conflict-resolution logic, see [Exploring Deal Registration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/explore-deal-registration.md).

**Parent Topic:**[Configuring Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-prm.md)

**Related topics**  


[Roles and components installed with Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/roles-and-components-of-partner-relationship-management.md)

[Data model for Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/data-model-for-partner-relationship-management.md)

[Use Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/use-prm.md)

