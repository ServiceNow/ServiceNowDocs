---
title: Configure an agent registration key
description: Configure an agent registration key so that you can deploy MID-less Agent Client Collector. Deploying MID-less Agent Client Collector enables you to use the MID Server for more persistent resources.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/agent-client-collector/agent-registration-key-configuration.html
release: brazil
product: Agent Client Collector
classification: agent-client-collector
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [ACC deployment - endpoints, Configuring Agent Client Collector, Agent Client Collector, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure an agent registration key

Configure an agent registration key so that you can deploy MID-less Agent Client Collector. Deploying MID-less Agent Client Collector enables you to use the MID Server for more persistent resources.

## Before you begin

Install the plugins necessary for deploying MID-less Agent Client Collector.

Role required: agent\_client\_collector\_admin

## About this task

**Important:** By default, the registration key you generate expires in 90 days. Update the **sn\_agent.registration\_key\_validity.days** property to change the validity duration.

## Procedure

1.  Navigate to **All** &gt; **Agent Client Collector** &gt; **Deployment** &gt; **Agent Registration Key**.

2.  Select **New**.

3.  In the **Name** field, enter a descriptive name for the registration key.

4.  To receive notifications when a registration key is soon to expire, select a group with a valid email address in the **Ownership Group** field.

    When keys are deleted via the Cleanup Agent Registration Keys scheduled job, the indicated group receives an email notification.

5.  Select **Submit**.


**Parent Topic:**[Deploying Agent Client Collector on endpoints](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/agent-client-collector/acc-endpoint-deployment.md)

**Related topics**  


[Installing MID-less Agent Client Collector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/agent-client-collector/acc-itom-cloud-services.md)

[Agent Client Collector Framework configuration properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/agent-client-collector/acc-framework-configuration-properties.md)

