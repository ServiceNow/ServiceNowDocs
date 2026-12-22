---
title: Policy enforcement audit tables
description: Audit tables record each policy enforcement run in detail, including the connector results and the reason behind an error, timeout, or skipped outcome.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/gov-pol-enforcement-audit-tables.html
release: brazil
topic_type: reference
last_updated: "2026-12-14"
reading_time_minutes: 3
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, Policies, enforcement activity, audit tables]
breadcrumb: [Reference, Controlling AI asset usage, Govern AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Policy enforcement audit tables

Audit tables record each policy enforcement run in detail, including the connector results and the reason behind an error, timeout, or skipped outcome.

Each enforcement run is recorded as one execution audit record. Three related tables hold the detail of that run: the result at each connector, the subjects the run applied to, and the resources it acted on. Each related record points back to its execution audit record.

## Execution audit

The **Execution audit** table \(`sn_ai_policy_fwk_execution_audit`\) contains one record for each enforcement run of every policy.

|Field|Description|
|-----|-----------|
|**Policy**|The policy that triggered the run.|
|**Policy version**|The version of the policy that the run enforced.|
|**Action**|The action the run carried out: **Block** or **Unblock**.|
|**Overall status**|The outcome of the run as a whole. See the status values that follow this table.|
|**Started at**|When the run began.|
|**Completed at**|When the run finished.|
|**Subject type**|The kind of subject the run applied to.|
|**Resource type**|The kind of resource the run acted on.|
|**Target table** and **Target document**|The record the run applied to, when the run targeted a single record.|
|**Additional params**|Extra parameters that were passed to the run.|
|**Caller scope**|The application scope that started the run, when one was supplied.|

The **Overall status** field has the following values:

|Value|Meaning|
|-----|-------|
|**Pending**|The run hasn't finished.|
|**Success**|Every unit of enforcement in the run succeeded.|
|**Partial**|Some units succeeded and others didn't.|
|**Error**|The run ended in an error.|
|**Skipped**|No connector applied to the run.|

## Execution audit item

The **Execution audit item** table \(`sn_ai_policy_fwk_execution_audit_item`\) contains the result of each unit of enforcement within a run. A policy that enforces through more than one connector produces separate items for each connector. This table holds the reason a unit failed, timed out, or was skipped.

|Field|Description|
|-----|-----------|
|**Execution audit**|The execution audit record that the item belongs to.|
|**Connector instance**|The connector instance that carried out the enforcement.|
|**Connector action**|The connector action that the framework called.|
|**Execution subject**|The subject that this unit of enforcement applied to.|
|**Execution resource**|The resource that this unit of enforcement acted on.|
|**Status**|The outcome of the unit. See the status values that follow this table.|
|**Audit message**|The message the connector reported for the unit, such as the reason for an error or a skip.|
|**Additional details**|Supplemental information about the outcome, recorded as JSON.|

The **Status** field has the following values:

|Value|Meaning|
|-----|-------|
|**Pending**|The connector hasn't reported a result yet.|
|**Success**|The connector enforced the unit.|
|**Partial**|The connector returned a report that included results other than success.|
|**Error**|The connector reported a failure.|
|**Skipped**|The connector didn't act on the unit.|
|**Timeout**|The call to the connector didn't return within its window.|

## Execution subject

The **Execution subject** table \(`sn_ai_policy_fwk_execution_subject`\) contains one record for each subject that a run applied to, such as a person or a group.

|Field|Description|
|-----|-----------|
|**Execution audit**|The execution audit record that the subject belongs to.|
|**Subject table**|The table that holds the subject record. Empty when the subject is identified by name only.|
|**Subject value**|The sys\_id of the subject record, or the subject name when no table applies.|

## Execution resource

The **Execution resource** table \(`sn_ai_policy_fwk_execution_resource`\) contains one record for each resource that a run acted on, such as a model or an AI agent.

|Field|Description|
|-----|-----------|
|**Execution audit**|The execution audit record that the resource belongs to.|
|**Resource table**|The table that holds the resource record. Empty when the resource is identified by name only.|
|**Resource value**|The sys\_id of the resource record, or the resource name when no table applies.|
|**Resource properties**|The property names and values recorded for the resource, stored as JSON.|

**Parent Topic:**[Policies reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-pol-reference.md)

