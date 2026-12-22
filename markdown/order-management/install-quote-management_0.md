---
title: Install Quote Management
description: You can install the Quote Management application \(sn\_quote\_mgmt\) if you have the admin role.The application includes demo data and installs related ServiceNow Store applications and plugins if they are not already installed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/install-quote-management\_0.html
release: brazil
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 2
breadcrumb: [Quote Management reference, Configure, price, quote, Reference, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Install Quote Management

You can install the Quote Management application \(sn\_quote\_mgmt\) if you have the admin role.The application includes demo data and installs related ServiceNow® Store applications and plugins if they are not already installed.

## Before you begin

-   Ensure that the application and all of its associated ServiceNow Store applications have valid ServiceNow entitlements. For more information, see [Get entitlement for a ServiceNow product or application](https://store.servicenow.com/$appstore.do#!/store/help?article=KB0030186).
-   Review the [Quote Management](https://store.servicenow.com/store/app/6fe967a21b246a50a85b16db234bcbea) application listing in the ServiceNow Store for information on dependencies, licensing or subscription requirements, and release compatibility.

Role required: admin

## About this task

The following items are installed with Quote Management:

-   Plugins
-   Store applications
-   Roles
-   Tables

For more information, see [Components installed with Quote Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/components-installed-quote-management.md).

## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

    Application Manager opens on the **Available for you** tab.

2.  Find the Quote Management application \(sn\_quote\_mgmt\) using the filter criteria and search bar.

    You can search for the application by its name or ID. If you cannot find the application, you might have to request it from the ServiceNow Store.

    Several applications have similar names. Confirm that the application ID is sn\_quote\_mgmt before you continue.

    A list of the versions available to you are displayed.

3.  Select the Quote Management application, and then select **Install**.

    In the Review Installation Details dialog box, any dependencies installed with your application are listed. To install a version other than the latest, select a version from the **Version** list in this dialog box.

4.  If you're prompted, follow the links to the ServiceNow Store to get any additional entitlements for dependencies.

5.  Load the demo data.

    Demo data are the sample records that describe application features for common use cases. Load the demo data when you first install the application on a development or test instance.

    Select one of the following depending on your entitlements:

<table><thead><tr><th align="left" id="d174920e220">

Demo data install task

</th><th align="left" id="d174920e223">

Description

</th></tr></thead><tbody><tr><td id="d174920e229">

**If demo data is available and you want to install it during setup**

</td><td>

Select the **Load demo data** check box during installation.

</td></tr><tr><td id="d174920e241">

**If you didn't load demo data during installation but want to load it now**

</td><td>

1.  Go to Application Manager.
2.  Search for and open Quote Management Data Model.
3.  In **Quick Actions**, select **Load demo data**.


</td></tr></tbody>
</table>6.  Under **Installation schedule**, select **Install now** or **Install later**, and then select **Install**.

    The Installation progress dialog box opens. To keep working while the installation runs, select **Run in background**.


**Parent Topic:**[Quote Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/quote-management-reference.md)

