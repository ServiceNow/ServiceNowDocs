---
title: Install Deal Registration
description: Install the plugin \(sn\_prm\_dr\), along with the demo data and installations that are related to ServiceNow Store applications and plugins.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/install-deal-registration-management.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [Configure Deal Registration, Partner Relationship Management, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Install Deal Registration

Install the plugin \(sn\_prm\_dr\), along with the demo data and installations that are related to ServiceNow® Store applications and plugins.

## Before you begin

-   Ensure that the application and all of its associated ServiceNow Store applications have valid ServiceNow entitlements. For more information, see [Get entitlement for a ServiceNow product or application](https://store.servicenow.com/$appstore.do#!/store/help?article=KB0030186).

Depending on your entitlements, you must install demo data after installation. Demo data comprises the sample records that describe application features for the common use cases.

Role required: admin

## About this task

The following items are installed with Deal Registration:

-   Plugins
-   Store applications
-   Roles
-   Tables

For more information on viewing components that are installed with an application, see [Find components installed with an application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/find-components.md).

## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

2.  Find the Deal Registration application \(sn\_prm\_dr\) using the filter criteria and search bar.

3.  In the **Review Installation Details** dialog box, review the dependent plugins and applications.

    If any dependencies require installation, install them before installing the application. If prompted, follow the links to the ServiceNow Store to get any additional entitlements for dependencies.

4.  If demo data is available and you want to install it, select the **Load demo data** check box, then select **Install**.

    Demo data are sample records that describe application features for common use cases. Load demo data when you first install the application on a development or test instance.

    **Warning:** If you don't load the demo data during installation, it's unavailable to load later. If the **Load Demo Data** option isn't available but you want demo data, load it after installing Partner Relationship Management.

5.  Select **Install**.


## Result

You have successfully installed the Deal Registration \(sn\_prm\_dr\) application.

**Parent Topic:**[Configure Deal Registration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-deal-registration.md)

**Related topics**  


[Configuring Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/configure-prm.md)

[Use Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/use-prm.md)

