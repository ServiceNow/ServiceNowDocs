---
title: Install Gifts and Entertainment Compliance
description: You can install the Gifts and Entertainment Compliance application \(sn\_lg\_gifts\) if you have the admin role. If the application does NOT include demo data or it does NOT install related applications and plugins, delete or revise the following sentence:
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/legal-gifts-and-entertainment/lsd-install-ge.html
release: australia
product: Legal Gifts and Entertainment
classification: legal-gifts-and-entertainment
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 2
breadcrumb: [Configure, Gifts and Entertainment Compliance, Legal Service Delivery Practice Applications, Legal Service Delivery, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Install Gifts and Entertainment Compliance

You can install the Gifts and Entertainment Compliance application \(sn\_lg\_gifts\) if you have the admin role.

## Before you begin

**Note:**

The Gifts and Entertainment Compliance application is installed automatically when you install the Legal Simple Compliance suite.

Gifts and Entertainment Compliance requires a separate subscription from the rest of the ServiceNow AI Platform.

To purchase a subscription, contact your ServiceNow account manager. When you purchase a subscription, certain plugins are activated automatically. If a paid plugin isn't activated automatically, you can manually activate it from the All Applications list in your instance.

**Note:**

Before purchasing a subscription, you can evaluate the feature on a non-production instance without charge by requesting it from the Now Support Service Catalog.

Role required: admin

## About this task

The following items are installed with Gifts and Entertainment Compliance:

-   Store applications
-   Roles
-   Flows
-   Tables

For more information, see [Components installed with Gifts and Entertainment Compliance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-gifts-and-entertainment/lsd-installed-with-ge.md).

## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

2.  Find the Gifts and Entertainment Compliance plugin \(sn\_lg\_gifts\) using the filter criteria and search bar.

    You can search for the plugin by its name or ID. If you cannot find a plugin, you might have to request it from ServiceNow personnel.

3.  Select **Install** to start the installation process.

    **Note:** When domain separation and delegated admin are enabled in an instance, the administrative user must be in the **global** domain. Otherwise, the following error appears: `Application installation is unavailable because another operation is running: Plugin Activation for <plugin name>.`

    You will see a message after installation is completed. For information about the components installed with a plugin, see [Find components installed with an application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/find-components.md).


**Parent Topic:**[Configure Gifts and Entertainment Compliance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-gifts-and-entertainment/lsd-ge-administration.md)

