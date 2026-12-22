---
title: Legacy: Execution Tracking Begin \(Mail Search\) action
description: The Execution Tracking - Begin \(Mail Search\) capability execution action creates an execution tracking record and marks the record state as Started. This action is used by all capability and implementation flows to keep track of their state.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/execution-tracking-begins-mail-search-activity.html
release: brazil
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Security Operations Integration - Email Search and Delete flow, Security Operations Integration- Email Search and Delete capability, Integration capabilities, Security Operations Integration Reference, Security Operations common functionality, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Legacy: Execution Tracking Begin \(Mail Search\) action

The Execution Tracking - Begin \(Mail Search\) capability execution action creates an execution tracking record and marks the record state as Started. This action is used by all capability and implementation flows to keep track of their state.

**Note:**

This feature is no longer deployed, enhanced, or supported. It has been replaced by Capability Implementation Execution. For details, see the [Deprecation Process \[KB0867184\]](https://support.servicenow.com/kb_view.do?sysparm_article=KB0867184) article in the Now Support knowledge base.

## Results

Possible results for this action are:

|Result|Description|
|------|-----------|
|Success|Execution tracking record has been created.|
|Failure|Could not create execution tracking record.|

## Input variables

Input variables determine the initial behavior of the action.

|Variable|Description|
|--------|-----------|
|capabilityId|System identifier of the Integration Capability being executed.|
|implementationId|System identifier of the integration capability implementation being executed.|
|taskId|System identifier for any task associated with the flow.|
|flowContextId|System identifier of the associated flow context record. Supplied by the system.|
|flowName|Name of the flow. Supplied by the system.|
|parentCapabilityExcutionId|System identifier of the audit record that launched the implementation flow. Only required for Integration Capability implementation flows, such as Splunk, Elasticsearch.|
|emailsearchId|The sysid of the email search record in the Email Search \[sn\_sec\_cmn\_email\_search\] table.|

## Output variables

The output variables contain data that can be used in subsequent actions.

|Variable|Description|
|--------|-----------|
|capabilityExecutionId|System identifier of the execution tracking record.|

-   [Get Supported Security Capabilities action](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/get-supported-security-capabilities-activity.md)
-   [Legacy: Capability Execution Tracking- No Impls action](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/execution-tracking-noimpls-activity.md)

**Parent Topic:**[Security Operations Integration - Email Search and Delete flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/secops-integ-email-search-delete.md)

