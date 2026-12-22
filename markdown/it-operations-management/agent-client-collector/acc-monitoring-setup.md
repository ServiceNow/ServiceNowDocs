---
title: Enable Agent Client Collector monitoring on the MID Server
description: Enable Agent Client Collector monitoring on the MID Server by configuring the Agent Client Collector framework \(ACC-F\) and Metric Intelligence extensions in a single action. Enabling Agent Client Collector monitoring also enables monitoring on agents connected to the MID Server.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/agent-client-collector/acc-monitoring-setup.html
release: brazil
product: Agent Client Collector
classification: agent-client-collector
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configuring ACC with a MID Server, ACC deployment - servers, Configuring Agent Client Collector, Agent Client Collector, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Enable Agent Client Collector monitoring on the MID Server

Enable Agent Client Collector monitoring on the MID Server by configuring the Agent Client Collector framework \(ACC-F\) and Metric Intelligence extensions in a single action. Enabling Agent Client Collector monitoring also enables monitoring on agents connected to the MID Server.

## Before you begin

-   Ensure that you have installed Agent Client Collector Monitoring.
-   Role required: evt\_mgmt\_admin

## Procedure

1.  Navigate to **All** &gt; **Agent Client Collector** &gt; **MID Servers**.

2.  On the MID Server page, select a MID Server to view the MID Server's details.

3.  In the **Related Links** section, select **Setup ACC Monitoring** and enter the relevant port number in the **MID Web Server Port** field of the dialog box.


## Result

The MID Server is configured to support both the Agent Client Collector and Metric Intelligence.

**Note:** You are prompted to enter a port number only on initial ACC Monitoring setup.

**Parent Topic:**[Configuring Agent Client Collector with a MID Server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/agent-client-collector/acc-configuring-with-mid.md)

