---
title: Install Contract Management Pro for Legal Service Delivery
description: Install the Contract Management Pro for Legal Service Delivery \(sn\_lg\_cnt\) application. The application installs demo data and related ServiceNow Store applications and plugins if they aren’t already installed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/legal-service-delivery/snlc-install-legal-contracts.html
release: australia
product: Legal Service Delivery
classification: legal-service-delivery
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Configure, Contract Management Pro for Legal Service Delivery, Integration with ServiceNow applications, Legal Service Delivery, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Install Contract Management Pro for Legal Service Delivery

Install the Contract Management Pro for Legal Service Delivery \(sn\_lg\_cnt\) application. The application installs demo data and related ServiceNow® Store applications and plugins if they aren’t already installed.

## Before you begin

-   Review the Contract Management Pro for Legal Service Delivery \(sn\_lg\_cnt\) application listing in the ServiceNow Store for information on dependencies, licensing or subscription requirements, and release compatibility.
-   For new customers adopting CM Pro for LSD, the base system legal intake forms—Non Disclosure Agreement, Third-Party Contract Review, and Contract Amendment and Renewal request intake forms—are hidden by default. If administrators enable these forms, they are available under **Home** &gt; **Legal Services** &gt; **Legal Agreements**.

    For existing customers, intake form behavior is preserved after upgrade. Whether the intake forms were enabled or disabled before the upgrade, that configuration remains unchanged.


Role required: admin

## About this task

The following items are installed with Contract Management Pro for Legal Service Delivery:

-   Store applications
-   Roles
-   Scheduled jobs
-   Tables

For more information, see [Components installed with Contract Management Pro for Legal Service Delivery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-service-delivery/snlc-components-cmpro.md)

## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

2.  Find the Contract Management Pro for Legal Service Delivery \(sn\_lg\_cnt\) application using the filter criteria and search bar.

    You can search for the application by its name or ID. If you can’t find the application, you might have to request it from the ServiceNow Store.

    The available versions are displayed.

3.  Select a version from the list and select **Install**.

    In the Review Installation Details dialog box, any dependencies installed with your application are listed.

4.  If you're prompted, follow the links to the ServiceNow Store to get any additional entitlements for dependencies.

5.  Select **Install**.


**Parent Topic:**[Configure Contract Management Pro for Legal Service Delivery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-service-delivery/snlc-config-sn-legal-contracts.md)

