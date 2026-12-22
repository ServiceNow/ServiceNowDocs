---
title: Configure settings on the consumer instance
description: As a consumer, you can configure and define default settings on your instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/service-exchange/service-bridge-v2-configure-consumer-settings.html
release: brazil
product: Service Exchange
classification: service-exchange
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure for consumers, Service Exchange for Consumers, Service Exchange]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure settings on the consumer instance

As a consumer, you can configure and define default settings on your instance.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **Service Exchange Consumer** &gt; **Provider Connections**.

2.  Select the Number link on the Provider Connections page.

3.  In the Related list, select the **Settings** tab and select **New**.

4.  In the Settings page, select the **Remote Record Producers**.

5.  Enable the **Auto activate remote record producer** check box if you want the remote record producers to be automatically activated.

    A new revision is activated automatically only when both of these conditions are met:

    -   Your instance builds all the components of the revision.
    -   No scripts in the revision are waiting for approval.
6.  Select the **Remote Task Definitions** tab.

7.  In the **Allowed tables** field, move the tables you want to expose to this provider for introspection to the Selected column.

8.  Enable the **Auto activate remote task definition** check box if you want the remote task definition to be automatically activated.

9.  Select the **Authorized Users** tab.

    -   Max authorized users: This field is available only if the Restrict authorized users flag has been enabled. Specify the maximum number authorized users that can be defined on the consumer's instance.
    -   Restrict authorized users: Select the check box if you want restrict the number of authorized users on the consumer's instance.
    -   Auto approve authorized users: If this check box is selected, authorized users created on the consumer instance are automatically approved.
10. Select **Update**.


