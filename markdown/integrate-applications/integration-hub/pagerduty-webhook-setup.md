---
title: Set up a bi-directional webhook for the PagerDuty spoke
description: Configure a webhook to subscribe to PagerDuty with a ServiceNow callback URL.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/integration-hub/pagerduty-webhook-setup.html
release: brazil
product: Integration Hub
classification: integration-hub
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 1
breadcrumb: [PagerDuty Spoke, Integration Hub spokes, Build integrations, Integration Hub, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Set up a bi-directional webhook for the PagerDuty spoke

Configure a webhook to subscribe to PagerDuty with a ServiceNow callback URL.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **PagerDuty Spoke** &gt; **Webhook** &gt; **PagerDuty Webhook Registries**.

2.  Click **New**.

3.  On the form, fill these values.

    |Field|Description|
    |-----|-----------|
    |Type|Select the object the webhook subscription should be scoped to.|
    |URL|Enter the callback URL in this format: `https://<ServiceNow-Instance-Name>.service-now.com/api/sn_pagerduty_spoke/pagerduty_webhook`.|
    |Events|Unlock events and select the events for which you want to subscribe to.|
    |Filter ID|Unique ID of the PagerDuty service or team that the webhook subscription applies to. Required only when **Type** is set to **Service Reference** or **Team Reference**.|

4.  Right-click the form header and click **Save**.

5.  Click **Create Subscription**.

    The value of **ID** is generated and the subscription is created.


