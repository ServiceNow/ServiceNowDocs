---
title: Reestablish connection after a clone for a consumer
description: After you clone your instance, you must reestablish the connection between the consumer and provider instances.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/service-exchange/service-bridge-v2-cloning-instances-con.html
release: australia
product: Service Exchange
classification: service-exchange
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Use for consumers, Service Exchange for Consumers, Service Exchange]
---

# Reestablish connection after a clone for a consumer

After you clone your instance, you must reestablish the connection between the consumer and provider instances.

## Before you begin

Role required: admin

The clone must be completed. For more information on cloning, see .

## About this task

After you clone an instance, Service Exchange disables the remote systems and sets the process sync definitions to inactive. The inbound and outbound connections move to an error or down state until you reactivate them. Reestablish the connection between the provider and consumer instances to resume data sync.

## Procedure

1.  Navigate to **All** &gt; **Service Exchange Consumer** &gt; **Provider Connections**.

    You see the Inbound and Outbound fields are in an error state.

2.  Open the Provider connection record by selecting the record number in the Number column.

3.  From the related list, select **RPS connections** &gt; **Provider Instance**.

4.  In the Process Sync Remote System Provider Instance page, select the **Validate and Activate Remote System** related links.

5.  Check for authentication errors.

    1.  In the **Outbound Queue States** related list, look for records with status **Error** and Error Info **User Not Authenticated**.

        **Note:** If any exist, upgrade the connection authorization. For V2.5.x or later.

    2.  Set the Status of each errored record to **Ready**.

    3.  Select **Validate and Activate Remote System** again.

6.  Activate inactive Capture Definitions.

    1.  Navigate to **All** &gt; **IntegrationHub** &gt; **Remote Process Sync** &gt; **Process Sync Definitions**.

    2.  Select the Service Exchange Customer Definition.

    3.  Select the Capture Definitions related list, change the state of all inactive capture definition to **Active**.


**Related topics**  


[Reestablish connection after a clone for a provider](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/service-exchange/service-bridge-v2-cloning-instances.md)

[Cloning instances with Service Exchange](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/service-exchange/service-bridge-v2-cloning.md)

