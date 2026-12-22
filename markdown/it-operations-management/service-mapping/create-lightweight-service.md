---
title: Create a Lightweight service
description: Create a Dynamic or Tag-Based service in Common Service Data Model \(CSDM\) that stores only current topology data.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/service-mapping/create-lightweight-service.html
release: australia
product: Service Mapping
classification: service-mapping
topic_type: task
last_updated: "2026-10-21"
reading_time_minutes: 2
keywords: [service mapping, lightweight service, create service]
breadcrumb: [Lightweight Service Model, Choose the right method for discovering and mapping services, Exploring Service Mapping, Service Mapping, ITOM Visibility, IT Operations Management]
---

# Create a Lightweight service

Create a Dynamic or Tag-Based service in Common Service Data Model \(CSDM\) that stores only current topology data.

## Before you begin

-   Verify that your instance release supports the Lightweight Service Model, starting with the Brazil release or Australia Patch 7.
-   Verify that the Domain Separation plugin isn't active on your instance.
-   Verify that Lightweight services are enabled by default. For more information, see [Enable Lightweight services by default](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/enable-lightweight-services-by-default.md).

Role required: app\_service\_admin

## About this task

When the **sn\_app\_service\_ext.sm.lightweight.by\_default** system property is `true`, the Dynamic and Tag-Based services that you create in CSDM are Lightweight. Manual services are created as regular services. For more information about the services that the property affects, see [Service Mapping Lightweight Service Model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/sm-lightweight-service-model.md).

## Procedure

1.  Navigate to **CSDM** &gt; **Manage Technology Management Services** &gt; **Service Instance**.

2.  Select **New**.

3.  Enter the name and short description of the service.

4.  Select **Next**.

5.  On the **Populate the Application Service** step, select **Choose a Method**.

6.  In the **Choose a Method** dialog box, in the **Service Population Method** field, select the service population method.

<table><thead><tr><th align="left" id="d619059e176">

Service population method

</th><th align="left" id="d619059e179">

Action

</th></tr></thead><tbody><tr><td id="d619059e185">

**Dynamic Service**

</td><td>

Select the **Levels** value. The **CMDB Table** field is read-only.

</td></tr><tr><td id="d619059e200">

**Tags**

</td><td>

Select one of the following options:-   **Use a list of tags**: Define the tag key-value pairs. The service includes only CIs that match all of the tag key-value pairs.
    1.  In the **Tag Key** field, enter a tag key.
    2.  In the **Value** field, enter a value. You can enter a value only after you enter a tag key.
    3.  To add another pair, select the **Add tag key value** icon. You can define up to three pairs.
-   **Use a candidate from a tag-based service family**: Select the **Tag-Based Service Family** and the **Service Candidate**.


</td></tr></tbody>
</table>7.  Select **Save**.

8.  Select **Next**.

9.  On the **Preview the Service** step, select **Done**.


## Result

The service is created as a Lightweight service. The **Convert to Lightweight** link doesn't appear on the service form.

To confirm that the service is Lightweight, personalize the service form to show the **metadata** field. For a Lightweight service, the field contains `modelDisabled: true`. For more information, see [Personalize a form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-user-interface/t_PersonalizeAForm.md).

## What to do next

For a Dynamic service, relate the CIs that you want as entry points to the service. The service map is built from these CIs.

You can also create a Tag-Based service from the Tag-based Service Mapping page in the Service Mapping workspace. For more information, see [Map your service instances using tags in the Service Mapping Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/map-tag-based-services-workspace.md).

