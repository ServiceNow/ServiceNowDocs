---
title: Configure catalog task forms for Simplified Request Management
description: Customize the catalog task forms that IT fulfiller staff use to complete employee request tasks, using Form Builder.
locale: en-us
canonical_url: https://www.servicenow.com/docs/r/it-service-management/configure-catalog-task-forms-request-management.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
keywords: [Request Management, catalog task forms, form configuration, Form Builder]
breadcrumb: [Configuring Simplified Request Management, Configuring the fulfiller experience in Simplified IT Service Management, Configure ITSM experiences in Simplified IT Service Management, Configure and integrate, Simplified IT Service Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure catalog task forms for Simplified Request Management

Customize the catalog task forms that IT fulfiller staff use to complete employee request tasks, using Form Builder.

## Before you begin

Role required: admin and sn\_request\_admin

## About this task

Catalog task forms are preconfigured to help fulfillers track and resolve an employee's request. The forms apply to users who have the `sn_service_desk_agent` role. You can modify the forms to add or remove fields that your fulfillers need.

## Procedure

1.  From the header of your ServiceNow instance, navigate to **All** &gt; **Admin Home**.

2.  From the **Manage your products** section, select **View product overview** for IT Service Management.

3.  On the Product Hub page for IT Service Management, from the Configure your product section, select **Configure**.

4.  On the Configuration Console, from the left navigation panel, select **ITSM fulfiller experience &gt; Request Management &gt; Catalog task forms**.

    The Catalog task forms configuration page displays the preconfigured catalog task form and options to customize it.

5.  In the Validate in Service Operations Workspace \(SOW\) section, review and update the catalog task form by performing the following:

    -   Log in as an IT fulfiller and navigate to SOW to view your customized form by selecting the **SOW** link.
    -   Log in as an admin to review the form experience and ensure all customizations display correctly by selecting the **SOW** link.
    -   Edit the catalog task form directly in Form Builder by selecting the **Form Builder** link.

        For information about configuring forms using Form Builder, see [Forms in Table Builder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/form-view-configuration.md).

6.  When you have finished configuring, select **Mark as configured** to save your settings and mark this step as complete.

    As an alternative to the form-based wizard, you can also complete this configuration through the **Configure with AI** conversational flow, accessible from the banner at the top of the page.


## Result

You have reviewed and configured the catalog task form experience used by your IT fulfiller staff.

## What to do next

Next, configure catalog task lists to choose the columns that IT fulfiller staff see when tracking catalog tasks.

**Parent Topic:**[Configuring Simplified Request Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/configuring-request-management-experience-in-it-service-management.md)

