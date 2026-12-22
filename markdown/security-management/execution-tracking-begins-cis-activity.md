---
title: Legacy: Execution Tracking - Begin \(CIs\) Flow Action
description: The Execution Tracking - Begin \(CIs\) flow action starts the auditing process for a Security Operations Integration flow that operates on configuration items \(CIs\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/execution-tracking-begins-cis-activity.html
release: brazil
topic_type: reference
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [Security Operations Integrations - Get Network Statistics flow, Security Operations Integration- Get Network Statistics capability, Integration capabilities, Security Operations Integration Reference, Security Operations common functionality, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Legacy: Execution Tracking - Begin \(CIs\) Flow Action

The **Execution Tracking - Begin \(CIs\)** flow action starts the auditing process for a Security Operations Integration flow that operates on configuration items \(CIs\).

The **Execution Tracking - Begin \(CIs\)** flow action can be used with any CI flow to begin recording the progress of the flow in an audit.

**Note:**

This feature is no longer deployed, enhanced, or supported. It has been replaced by Capability Implementation Execution. For details, see the [Deprecation Process \[KB0867184\]](https://support.servicenow.com/kb_view.do?sysparm_article=KB0867184) article in the Now Support knowledge base.

## Results

Possible results for this flow action are:

|Result|Description|
|------|-----------|
|Success|An audit record is created.|

## Input variables

Input variables determine the initial behavior of the flow action.

<table id="table_pgm_tfy_jr"><thead><tr><th>

Variable

</th><th>

Description

</th></tr></thead><tbody><tr><td>

capabilityId

</td><td>

System identifier of the Integration Capability being executed.

</td></tr><tr><td>

isImpl

</td><td>

Flag that specifies whether auditing is done for an Integration Capability flow or an Integration Capability implementation flow. Possible values are: -   false - denotes auditing on an abstract Integration Capability flow such as Sightings Search. \(default.\)
-   true - denotes auditing on an Integration Capability implementation flow. For example, Splunk or Elasticsearch.

</td></tr><tr><td>

taskId

</td><td>

System identifier for any task associated with the flow.

</td></tr><tr><td>

ciList

</td><td>

One or more Configuration Items \(CI\)s to perform the desired action against in the following format: ```
["sysId", "sysId"]
```

or ```
"sysId"
```

 Used as a flow input.

</td></tr><tr><td>

flowContextId

</td><td>

System identifier of the associated flow context record. Supplied by the system.

</td></tr><tr><td>

flowName

</td><td>

Name of the flow. Supplied by the system.

</td></tr><tr><td>

parentCapabilityExcutionId

</td><td>

System identifier of the audit record that launched the implementation flow. Only required for Integration Capability implementation flows such as Splunk, Elasticsearch.

</td></tr></tbody>
</table>## Output variables

The output variables contain data that can be used in subsequent activities.

|Variable|Description|
|--------|-----------|
|capabilityExecutionId|System identifier of the audit record.|

The flow process actions include:

-   [Get Supported Security Capabilities action](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/get-supported-security-capabilities-activity.md)
-   [Legacy: Capability Execution Tracking- No Impls action](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/execution-tracking-noimpls-activity.md)

**Parent Topic:**[Security Operations Integrations - Get Network Statistics flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/secops-integration-get-network-stats-workflow.md)

