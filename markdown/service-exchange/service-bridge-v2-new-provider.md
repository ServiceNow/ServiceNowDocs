---
title: Set up a Service Exchange provider record
description: Set up a new provider record to establish a unique identifier for the Service Exchange for Providers \(sn\_sb\_pro\) application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/service-exchange/service-bridge-v2-new-provider.html
release: brazil
product: Service Exchange
classification: service-exchange
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure for providers, Service Exchange for Providers, Service Exchange]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set up a Service Exchange provider record

Set up a new provider record to establish a unique identifier for the Service Exchange for Providers \(sn\_sb\_pro\) application.

## Before you begin

-   Role required: admin, sn\_sb.admin

## About this task

This one-time setup task must be completed from your ServiceNow instance.

## Procedure

1.  Navigate to **All** &gt; **Service Exchange Provider** &gt; **Provider**.

2.  Enter a name for the provider.

    This can contain only alphanumeric characters and dashes. Names that include spaces or special characters result in an error.

3.  Enter a name of company.

    Company that represents your organization as the Service Exchange provider.

4.  Select **Submit**.


## Result

The provider record is created in the Provider \[sn\_sb\_pro\_provider\] table. This record links all provider-side Service Exchange records. You must create it before you can register consumers.

