---
title: Legacy: Capability Execution Tracking- No Impls action
description: The Capability Execution Tracking - No Impls flow action creates an error record when no integration capability implementation is found.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/execution-tracking-noimpls-activity.html
release: brazil
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Common Security Operations integration flows and orchestration activities, Security Operations Integration Reference, Security Operations common functionality, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Legacy: Capability Execution Tracking- No Impls action

The Capability Execution Tracking - No Impls flow action creates an error record when no integration capability implementation is found.

The Capability Execution Tracking- No Impls action can be used with any abstract integration capability flow to handle the error condition when no configured capability implementation is available.

**Note:**

This feature is no longer deployed, enhanced, or supported. It has been replaced by Capability Implementation Execution. For details, see the [Deprecation Process \[KB0867184\]](https://support.servicenow.com/kb_view.do?sysparm_article=KB0867184) article in the Now Support knowledge base.

## Results

Possible results for this action are:

|Result|Description|
|------|-----------|
|Success|The execution tracking record state is set to **Error** and a message indicating the error is recorded.|

## Input variables

Input variables determine the initial behavior of the action.

|Variable|Description|
|--------|-----------|
|capabilityExecutionId|System identifier for the audit record. Output from the action used to begin execution tracking.|
|flowName|Name of the flow. Supplied by the system.|

## Output variables

There are no output variables.

**Parent Topic:**[Common Security Operations integration flows and orchestration activities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/common-wf-activities.md)

