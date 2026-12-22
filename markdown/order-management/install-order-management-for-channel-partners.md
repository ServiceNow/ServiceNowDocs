---
title: Install Order Management for Channel Partners
description: Install Order Management for Channel Partners \(sn\_prm\_orm\) to manage the order life cycle for indirect sales.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/install-order-management-for-channel-partners.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [Install sales applications \(optional\), Partner Relationship Management, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Install Order Management for Channel Partners

Install Order Management for Channel Partners \(sn\_prm\_orm\) to manage the order life cycle for indirect sales.

## Before you begin

-   Ensure that the application and all of its associated ServiceNow Store applications have valid ServiceNow entitlements. For more information, see [Get entitlement for a ServiceNow product or application](https://store.servicenow.com/$appstore.do#!/store/help?article=KB0030186).

Role required: admin

## About this task

**Note:** This application is optional. Installing it also installs Sales Common for Channel Partners and the Business Location sales applications.

The Order Management for Channel Partners \(sn\_prm\_orm\) plugin facilitates management of the entire order life cycle, specifically for indirect sales. It does not include demo data.

The following items are installed with the Order Management for Channel Partners plugin \(sn\_prm\_orm\):

-   Plugins
-   Store applications
-   Role: sn\_prm\_orm.order\_partner\_ui

For more information on viewing components that are installed with an application, see [Find components installed with an application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/find-components.md).

## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

2.  Find Order Management for Channel Partners \(sn\_prm\_orm\), using the filter criteria and search bar.

    You can search by application name or ID. If you cannot find the application, request it from the ServiceNow Store.

    A list of available versions appears.

3.  Select a version from the list, then select **Install**.

4.  In the **Review Installation Details** dialog box, review the dependent plugins and applications.

    If any dependencies require installation, install them before installing the application. If prompted, follow the links to the ServiceNow Store to get any additional entitlements for dependencies.

5.  Select **Install**.


## Result

You have successfully installed the Order Management for Channel Partners \(sn\_prm\_orm\) application.

**Parent Topic:**[Sales applications for channel partners](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/install-sales-applications.md)

**Related topics**  


[Use Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/use-prm.md)

