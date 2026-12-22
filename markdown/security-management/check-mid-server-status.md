---
title: Check MID Server Status
description: Determines whether the MID Server identified in the MID Server Host field of the integration's configuration is up and running. If the field is set to Any, the flow action verifies that any MID Server is up and running.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/check-mid-server-status.html
release: brazil
topic_type: reference
last_updated: "2026-11-30"
reading_time_minutes: 1
keywords: [Check MID Server Status, MID Server status, mid\_server\_live, verify MID Server is running]
breadcrumb: [Security Operations Carbon Black Integration - Get Running Processes Flow, Security Operations Integration- Get Running Processes capability, Integration capabilities, Security Operations Integration Reference, Security Operations common functionality, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Check MID Server Status

Determines whether the MID Server identified in the **MID Server Host** field of the integration's configuration is up and running. If the field is set to **Any**, the flow action verifies that any MID Server is up and running.

The Check MID Server Status flow action can be used with any flow to check for the presence of a running MID Server within the flow.

## Results

Possible results for this flow action are:

|Result|Description|
|------|-----------|
|Success|The MID Server status was checked and the `mid_server_live` value was returned.|
|Failure|The MID Server status check failed. More error information is available in the flow action output error.|

## Input variables

Input variables determine the initial behavior of the flow action.

<table id="table_pgm_tfy_jr"><thead><tr><th>

Variable

</th><th>

Description

</th></tr></thead><tbody><tr><td>

capabilityExecutionId

</td><td>

The ID of the capability being executed.

</td></tr><tr><td>

flowName

</td><td>

The name of the flow being executed.

</td></tr><tr><td>

mid\_server\_host

</td><td>

The MID Server identified in the **MID Server Host** field of the integration's configuration.If the field is set to **Any**, any MID Server is checked.

</td></tr></tbody>
</table>## Output variables

The output variables contain data that can be used in subsequent activities.

|Variable|Description|
|--------|-----------|
|mid\_server\_live|Identifies whether the MID Server identified in the **MID Server Host** field of the integration's configuration is up and running. If the field is set to **Any**, the flow action verifies that any MID Server is up and running. The value is `true` if the MID Server is up and running, and `false` otherwise.|

If the value of `mid_server_live` is `false`, check the status of the MID Server in the MID Servers list, resolve any issues, and then run the flow again. A running MID Server has a **Status** of **Up** and a **Validated** value of **Yes**, as shown in the following example.

\[Omitted image "check-mid-status.png"\] Alt text: Check MID Server Status flow action configuration interface

**Parent Topic:**[Security Operations Carbon Black Integration - Get Running Processes Flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/secops-integration-cb-get-running-processes-workflow.md)

