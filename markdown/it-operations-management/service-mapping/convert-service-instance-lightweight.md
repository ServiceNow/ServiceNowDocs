---
title: Convert a service instance to Lightweight Service Model
description: Convert a Service Mapping service instance to Lightweight to minimize storage footprint and optimize performance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/service-mapping/convert-service-instance-lightweight.html
release: brazil
product: Service Mapping
classification: service-mapping
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [service mapping, lightweight service, convert service, service architecture]
breadcrumb: [Lightweight Service Model, Choose the right method for discovering and mapping services, Exploring Service Mapping, Service Mapping, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Convert a service instance to Lightweight Service Model

Convert a Service Mapping service instance to Lightweight to minimize storage footprint and optimize performance.

## Before you begin

-   Verify that Service Mapping Plus version 1.24.1 or later is installed.
-   Verify that your instance release supports the Lightweight Service Model, starting with the Brazil release or Australia Patch 7.
-   Verify that the Domain Separation plugin isn't active on your instance. The Lightweight Service Model isn't supported on instances where this plugin is active, so the **Convert to Lightweight** link doesn't appear. Services on these instances use the traditional model with historical snapshots.
-   To migrate impact rules with the service, verify that the Event Management plugin \(com.glideapp.itom.snac\) is active. Without the plugin, the conversion still runs, but the impact rules aren't migrated.
-   Verify that the service is a Tag-Based or Dynamic service.
-   Verify that the service isn't already Lightweight and that no conversion is pending for it.

Role required: service\_mapping\_admin

## About this task

When you convert a service instance to Lightweight, the system deletes the existing historical snapshot data and reconfigures the service to operate under the Lightweight architecture. The service continues to calculate membership automatically, but only current state data is retained going forward. The history timeline is also removed, so you can't view past service topology states for the service.

**Note:** Converting a service instance to Lightweight is permanent and irreversible.

Dynamic and Tag-based service instances are currently supported for conversion to Lightweight.

For detailed information on the Lightweight Service Model, see [Service Mapping Lightweight Service Model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/service-mapping/sm-lightweight-service-model.md).

## Procedure

1.  In the navigation filter, enter: `cmdb_ci_service_calculated_list.do`.

2.  In the **Calculated Application Services** list, select a service instance of type Dynamic or Tag-Based.

3.  In the **Related Links** section of the service record, select **Convert to Lightweight**.

4.  In the confirmation dialog box, review the warning about deleting historical data.

    1.  To preserve historical snapshots, select **Cancel** and complete any required analysis first.

    2.  If you're ready to proceed, select **Convert**.

    A notification appears: "Converting service to Lightweight. This may take a few minutes." Keep the page open during the conversion process. Don't navigate away or close the page until the conversion is complete.


## Result

The service operates under the Lightweight Service Model. The **Convert to Lightweight** link no longer appears in the **Related Links** section of the service record.

To confirm the conversion, in the navigation filter, enter `sm_lightweight_conversion_log_list.do` to open the Sm Lightweight Conversion Log \[sm\_lightweight\_conversion\_log\] table. Find the record for the service with the direction To Lightweight. A status of Success confirms the conversion. For a status of Failure, the error message shows the cause.

You can also personalize the service form to show the **metadata** field. For a Lightweight service, the field contains `modelDisabled: true`. For more information, see [Personalize a form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/t_PersonalizeAForm.md).

