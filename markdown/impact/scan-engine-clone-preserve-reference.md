---
title: Scan Engine clone profile
description: The base system Scan Engine preservers and exclusions to add to a clone profile.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/impact/scan-engine-clone-preserve-reference.html
release: brazil
topic_type: reference
last_updated: "2026-12-07"
reading_time_minutes: 1
breadcrumb: [Scan Engine reference, Impact reference, Impact]
---

# Scan Engine clone profile

The base system Scan Engine preservers and exclusions to add to a clone profile.

## Preservers

Refer to [Preserve Scan Engine data during a clone](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/scan-engine-clone-preserve-task.md) for configuration steps.

Add each of the following records as a preserver on the source instance.

|Name|
|----|
|SE Application File|
|SE: Applies To|
|SE: Defintions|
|SE: Exception Reason|
|SE: Finding Policies|
|SE: My SN Instances|
|SE: Package Collection|
|SE: Package Suite|
|SE: Package Top Level Suite|
|SE: Properties|
|SE: Real-time Error Prevention|
|SE: Resolved Finding History|
|SE: Scan Engine Findings|
|SE: Scan Findings History|
|SE: Suites|
|SE: Summary Scan|
|SE: Summary Scan Details|
|SE: Team Leads|

## Exclusions

Add each of the following records as an exclusion on the source instance.

|Name|
|----|
|SE: Resolved Finding History|
|`sn_se_applicable_table`|
|`sn_se_definition`|
|`sn_se_definition_approval`|
|`sn_se_exception_reason`|
|`sn_se_finding`|
|`sn_se_m2m_summary_scan`|
|`sn_se_my_sn_instances`|
|`sn_se_onsubmit_prevention`|
|`sn_se_portal_user`|
|`sn_se_scan_result`|
|`sn_se_suite`|
|`sn_se_summary_scan_detail`|
|`sn_se_summary_scan_progress`|

**Parent Topic:**[Scan Engine reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/scan-engine-reference.md)

