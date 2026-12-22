---
title: Install Order Management
description: You can install the Order Management application \(sn\_ind\_tmt\_orm\) or the Order Management for Telecommunications, Media, and Technology application \(sn\_om\_tmt\) if you have the admin role. The application includes demo data and installs related ServiceNow Store applications and plugins if they are not already installed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/order-mgt-install-providers.html
release: brazil
topic_type: task
last_updated: "2026-11-17"
reading_time_minutes: 2
breadcrumb: [Order management, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Install Order Management

You can install the Order Management application \(sn\_ind\_tmt\_orm\) or the Order Management for Telecommunications, Media, and Technology application \(sn\_om\_tmt\) if you have the admin role. The application includes demo data and installs related ServiceNow® Store applications and plugins if they are not already installed.

## Before you begin

-   Ensure that the application and all of its associated ServiceNow Store applications have valid ServiceNow entitlements. For more information, see [Get entitlement for a ServiceNow product or application](https://store.servicenow.com/$appstore.do#!/store/help?article=KB0030186).
-   Review the [Order Management](https://store.servicenow.com/store/app/813bab2a1b246a50a85b16db234bcb8e) application listing in the ServiceNow Store for information on dependencies, licensing or subscription requirements, and release compatibility.

Role required: admin

## About this task

The following items are installed with Order Management:

-   Plugins
-   Store Applications
-   Roles
-   Scheduled jobs
-   Tables

For more information, see [Components installed with Order Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/components-installed-with-order-management.md).

## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

2.  Find the Order Management application using the filter criteria and search bar.

    You can search for the application by its name or ID. If you cannot find the application, you might have to request it from the ServiceNow Store.

    -   Order Management \(sn\_ind\_tmt\_orm\): Select this app to install the Order Management application.
    -   Order Management for Telecommunications, Media, and Technology \(sn\_om\_tmt\): Select this app if you have a Telecommunications Service Management subscription. This installs the Order Management application, and the Telecommunication Open APIs \(sn\_tmf\_api\) for the TM Forum API REST specifications: Product Catalog, Service Catalog, Product Order, Service Order, Product Inventory, and Technical Service Qualification.
3.  Select a version from the list and select **Install**.

    In the Review Installation Details dialog box, any dependencies installed with your application are listed.

4.  If you're prompted, follow the links to the ServiceNow Store to get any additional entitlements for dependencies.

5.  Load the demo data.

    Select one of the following depending on your entitlements:

<table><thead><tr><th>

Demo data install task

</th><th>

Description

</th></tr></thead><tbody><tr><td>

If demo data is available and you want to install it during setup.

</td><td>

a. Select **Load Demo Data** checkbox during installation.

 b. Select **Install**.

</td></tr><tr><td>

If you didn't load demo data during installation but want to load it now.

</td><td>

a. Go to Application Manager

 b. Search and open Order Management.

 c. In Quick Actions, select **Load demo data**.

</td></tr></tbody>
</table>
**Parent Topic:**[Configuring Order Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/order-mgt-configuring.md)

**Related topics**  


[Order management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/explore-order-management.md)

[Using Order Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/using-order-management.md)

