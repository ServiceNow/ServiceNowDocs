---
title: Install Data Catalog store applications
description: You can install the Data Catalog application \(sn\_dcg\_app\) if you have the admin role. The application installs related ServiceNow Store applications and plugins if they are not already installed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/install-data-catalog-store-applications.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, Data Catalog, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Install Data Catalog store applications

You can install the Data Catalog application \(sn\_dcg\_app\) if you have the admin role. The application installs related ServiceNow® Store applications and plugins if they are not already installed.

## Before you begin

-   Ensure that the application and all of its associated ServiceNow Store applications have valid ServiceNow entitlements. For more information, see [Get entitlement for a ServiceNow product or application](https://store.servicenow.com/$appstore.do#!/store/help?article=KB0030186).
-   Review the Data Catalog application listing in the ServiceNow Store for information on dependencies, licensing or subscription requirements, and release compatibility.
-   If your organization operates in a regulated market, use MID Server for metadata collectors. For details, see [Metadata collector deployment models](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/metadata-collector-deployment-models.md) and [KB0743854](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB0743854).
-   Ensure that the AI Search application is enabled on your instance by navigating to **All** &gt; **AI Search** &gt; **AI Search Status**. If AI search is not enabled, select **Request AI Search**.

Role required: admin

## About this task

The following items are installed with Data Catalog:

-   Plugins
-   Store applications
-   Roles
-   Scheduled jobs
-   Tables

## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

2.  Find the ServiceNow Data Catalog \(sn\_dcg\_app\) store application using the filter criteria and search bar.

    You can search for the application by its name or ID. If you cannot find the application, you might have to request it from the ServiceNow Store.

    A list of the versions available to you are displayed.

3.  Select a version from the list and select **Install**.

    In the Review Installation Details dialog box, any dependencies installed with your application are listed.

4.  If you're prompted, follow the links to the ServiceNow Store to get any additional entitlements for dependencies.

5.  Select **Install**.


**Parent Topic:**[Configure data catalog](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/configure-data-catalog.md)

