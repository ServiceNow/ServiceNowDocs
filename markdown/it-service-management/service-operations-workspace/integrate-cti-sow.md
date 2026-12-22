---
title: Enable Computer Telephony Integration providers to interact with the Service Operations Workspace
description: Enable an agent \(with the sn\_openframe\_user role\) to receive inbound calls and place outbound calls using the Computer Telephony Integration \(CTI\) interface.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/service-operations-workspace/integrate-cti-sow.html
release: brazil
product: Service Operations Workspace
classification: service-operations-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configuring Service Operations Workspace for ITSM to improve your experience, Configuring Service Operations Workspace for ITSM, Service Operations Workspace for ITSM, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Enable Computer Telephony Integration providers to interact with the Service Operations Workspace

Enable an agent \(with the sn\_openframe\_user role\) to receive inbound calls and place outbound calls using the Computer Telephony Integration \(CTI\) interface.

## Before you begin

The following plugins must be enabled:

-   com.snc.notify
-   com.snc.cti
-   com.sn\_openframe

For more information about installing and enabling a plugin, see [Activate a plugin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_ActivateAPlugin.md).

Role required: admin

## About this task

The CTI integration helps an agent call a user using the phone number in the user profile and contact cards. The ServiceNow application uses the OpenFrame API when an agent initiates a call. The OpenFrame API helps the ServiceNow AI Platform® communicate with the connectors, such as an Amazon connector, already configured in the application.

For more information about CTI integration, see [Integrating with Computer Telephony Integration \(CTI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/cti-csm-integration.md).

For more information on the various OpenFrame APIs, see [openFrameAPI - Client](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/c_openFrameAPI.md).

## Procedure

1.  Navigate to **All** &gt; **sys\_properties.list**.

2.  Open the **sn\_sow.default\_call\_from\_contact\_page** property.

3.  In the **Value** field, specify `CTI`.

4.  Select **Update**.


**Parent Topic:**[Configuring Service Operations Workspace for ITSM to improve your experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/service-operations-workspace/configuring-sow-to-improve-experience.md)

