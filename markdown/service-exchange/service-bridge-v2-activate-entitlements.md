---
title: Activate a remote record producer in Service Exchange
description: Activate entitlements to use a service or product that you have purchased.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/service-exchange/service-bridge-v2-activate-entitlements.html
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

# Activate a remote record producer in Service Exchange

Activate entitlements to use a service or product that you have purchased.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **Service Exchange Consumer** &gt; **Provider Connections**.

2.  Select the Number column to navigate to the Provider connection record.

    The list of entitlements available is displayed.

3.  Select the Remote record producers related list and select a remote record producer that you want to activate.

4.  In the Remote record producer page, select **Activate** to activate the entitlement.

    If the remote record producer contains scripts, the scripts get automatically approved when you select **Activate**.

    **Note:** If your instance couldn't build all the components of the revision, you can't activate it. The form displays a message with a link to the issue. To fix the revision, see [Resolve an incomplete remote record producer revision](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/service-exchange/resolve-incomplete-record-revision.md).

5.  Approve scripts individually from the **Remote Script Approvals** tab.

    1.  In the Approved column, change the script status to true.

    You must approve all the scripts to activate the remote record producer. If you don't approve all the scripts, you can't activate the remote record producer.


