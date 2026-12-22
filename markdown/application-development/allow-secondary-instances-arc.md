---
title: Allow Arc users to add secondary instances
description: Turn on the multi instance capability for a policy, so that its users can connect ServiceNow Arc to secondary ServiceNow instances.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/allow-secondary-instances-arc.html
release: brazil
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 1
keywords: [multi instance, secondary instances, capability overrides, feature:multi\_instance]
breadcrumb: [Configure, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Allow Arc users to add secondary instances

Turn on the multi instance capability for a policy, so that its users can connect ServiceNow Arc to secondary ServiceNow instances.

## Before you begin

Role required: sn\_app\_arc.admin

## About this task

-   The `feature:multi_instance` capability controls whether users can add secondary instances. It's off by default.
-   Your policy on the primary instance still governs every action, whichever instance a chat uses.
-   Secondary instances follow your network rules like any other site. If the Web Automation default is `deny`, add a network rule that allows them. For more information, see [Control Web Automation access for Arc users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/browser-network-access-arc.md).

## Procedure

1.  Navigate to **All** &gt; **ServiceNow Arc** &gt; **Policies** &gt; **Arc Agent Policies**.

2.  Open the policy assigned to the users who need secondary instances.

3.  Select the **Capability Overrides** tab, and then select **New**.

4.  In the **Capability** field, select **multi\_instance**.

5.  In the **Override Value** field, enter `true`.

6.  Confirm that **Active** is selected, and then select **Submit**.


## Result

After their next policy sync, users covered by the policy can add secondary instances from the ServiceNow connector in Arc.

**Parent Topic:**[Configuring ServiceNow Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/servicenow-cowork-configuring.md)

