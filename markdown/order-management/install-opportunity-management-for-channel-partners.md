---
title: Install Opportunity Management for Channel Partners
description: Install Opportunity Management for Channel Partners \(sn\_prm\_opptym\) to manage opportunities for channel partner sales.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/install-opportunity-management-for-channel-partners.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [Install sales applications \(optional\), Partner Relationship Management, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Install Opportunity Management for Channel Partners

Install Opportunity Management for Channel Partners \(sn\_prm\_opptym\) to manage opportunities for channel partner sales.

## Before you begin

-   Ensure that the application and all of its associated ServiceNow Store applications have valid ServiceNow entitlements. For more information, see [Get entitlement for a ServiceNow product or application](https://store.servicenow.com/$appstore.do#!/store/help?article=KB0030186).

Role required: admin

## About this task

**Note:** This application is optional. Installing it also installs Sales Common for Channel Partners and the Business Location sales applications.

The Opportunity Management for Channel Partners \(sn\_prm\_opptym\) plugin facilitates the opportunity management life cycle for channel partners.

The following items are installed with the Opportunity Management for Channel Partners plugin \(sn\_prm\_opptym\):

-   Plugins
-   Store applications
-   Role: sn\_prm\_opptym.oppty\_partner\_ui

For more information on viewing components that are installed with an application, see [Find components installed with an application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/find-components.md).

## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

2.  Find Opportunity Management for Channel Partners \(sn\_prm\_opptym\), using the filter criteria and search bar.

    You can search by application name or ID. If you cannot find the application, request it from the ServiceNow Store.

    A list of available versions appears.

3.  Select a version from the list, then select **Install**.

4.  In the **Review Installation Details** dialog box, review the dependent plugins and applications.

    If any dependencies require installation, install them before installing the application. If prompted, follow the links to the ServiceNow Store to get any additional entitlements for dependencies.

5.  If demo data is available and you want to install it, select the **Load demo data** check box, then select **Install**.

    Demo data are sample records that describe application features for common use cases. Load demo data when you first install the application on a development or test instance.

    **Warning:** If you don't load the demo data during installation, it's unavailable to load later. If the **Load Demo Data** option isn't available but you want demo data, load it after installing Opportunity Management for Channel Partners.

6.  Select **Install**.


## Result

You have successfully installed the Opportunity Management for Channel Partners \(sn\_prm\_opptym\) application.

**Parent Topic:**[Sales applications for channel partners](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/install-sales-applications.md)

**Related topics**  


[Install Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/install-partner-relationship-management.md)

