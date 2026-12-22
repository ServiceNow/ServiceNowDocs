---
title: Reestablish connection after a clone for a provider
description: After you clone your instance, you must reestablish the connection between the provider and consumer instances.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/service-exchange/service-bridge-v2-cloning-instances.html
release: brazil
product: Service Exchange
classification: service-exchange
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Use for providers, Service Exchange for Providers, Service Exchange]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Reestablish connection after a clone for a provider

After you clone your instance, you must reestablish the connection between the provider and consumer instances.

## Before you begin

Role required: admin

The clone must be completed using a custom clone profile configured as described in List of preservers and exclusions tables for cloning. For more information on cloning, see [Instance Clone](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/system-clone-landing.md).

## About this task

After you clone your Service Exchange, the inbound and outbound connections move to an error or down state. You must reestablish the connection between provider and consumer target instances to promote proper functionality.

## Procedure

1.  Navigate to **All** &gt; **Service Exchange Provider** &gt; **Consumer**.

    You see the Inbound and Outbound fields for the cloned consumer are in an error state.

2.  Open the Consumer connection record by selecting the record number in the Number column.

3.  From the related list, select **RPS connections** &gt; **Consumer Instance**.

4.  In the Process Sync Remote System Consumer Instance page, select the **Validate and Activate Remote System** related links.

5.  Check for authentication errors.

    1.  In the **Outbound Queue States** related list, look for records with status **Error** and Error Info **User Not Authenticated**.

        **Note:** If any exist, upgrade the connection authorization. For V2.5.x or later.

    2.  Set the Status of each errored record to **Ready**.

    3.  Select **Validate and Activate Remote System** again.

6.  Activate inactive Capture Definitions.

    1.  Navigate to **All** &gt; **IntegrationHub** &gt; **Remote Process Sync** &gt; **Process Sync Definitions**.

    2.  Select the Service Exchange Provider Definition.

    3.  Select the Capture Definitions related list, change the state of all inactive capture definition to **Active**.


## Result

The state of the Outbound and the Inbound fields changes to **Active**.

**Parent Topic:**[Using Service Exchange for providers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/service-exchange/service-bridge-v2-administer.md)

**Related topics**  


[Reestablish connection after a clone for a consumer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/service-exchange/service-bridge-v2-cloning-instances-con.md)

[Cloning instances with Service Exchange](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/service-exchange/service-bridge-v2-cloning.md)

