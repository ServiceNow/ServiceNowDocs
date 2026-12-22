---
title: Troubleshooting Apple Business scheduled jobs
description: Use the Asset Job Log \[asset\_job\_log\] table to check the results of the Apple Business scheduled jobs and fix failed runs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/hardware-asset-management/apple-business-job-log-reference.html
release: brazil
product: Hardware Asset Management
classification: hardware-asset-management
topic_type: reference
last_updated: "2026-12-11"
reading_time_minutes: 3
breadcrumb: [Reference, Hardware Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Troubleshooting Apple Business scheduled jobs

Use the Asset Job Log \[asset\_job\_log\] table to check the results of the Apple Business scheduled jobs and fix failed runs.

## Jobs that write log records

Each weekly run of these jobs creates its own log record:

|Job|Description|
|---|-----------|
|**Download Asset Warranty Information - Apple**|Retrieves AppleCare and warranty coverage for Apple assets.|
|**Download Model Information - Apple**|Fills in empty model numbers on Apple models.|

## Log record fields

|Field|Description|
|-----|-----------|
|Name|Name of the job.|
|Status|State of the run: In progress, Completed, Completed with errors, or Failed.|
|Start time, end time, and duration|When the run started and ended, and how long it took.|
|Comments|A short result message.|

## Status values

|Status|Description|
|------|-----------|
|In progress|The job is running.|
|Completed|No assets or models failed. Skipped and not found items don't change this status.|
|Completed with errors|Some items failed and some succeeded.|
|Failed|Every item failed, or the run stopped. A run that doesn't start also has this status.|

## Result messages

When a run finishes, the Comments field reads `Processed N, skipped N, not found N, failed N`.

If every item fails, the Comments field reads `All N assets failed` or `All N models failed`.

## Counts for the warranty job

The warranty job counts each asset.

|Count|Description|
|-----|-----------|
|Processed|The integration found coverage and saved it.|
|Skipped|Apple returned no coverage.|
|Not found|The serial number isn't enrolled in your Apple Business organization.|
|Failed|Apple returned a rate limit or another error.|

## Counts for the model job

The model job counts each model.

|Count|Description|
|-----|-----------|
|Processed|The integration found a part number and saved it as the model number.|
|Skipped|The model has no assets that qualify for a lookup in Apple Business, so the integration did not check it with Apple.|
|Not found|The integration checked at least one asset of the model with Apple, but it didn't return any part number.|
|Failed|A lookup for the model returned an error in this run. The integration checks the model again on the next weekly run.|

**Note:** The integration checks failed and skipped items again on the next weekly run.

## Authentication failure

If Apple rejects the connection, the run stops and the status is Failed. The Comments field reads `Apple Business authentication failed (401), run stopped`, followed by the counts so far.

To fix this, check the Client ID, Key ID, and key store of the Apple Business connection.

## Runs that don't start

When a run doesn't start, the log shows one record with the status Failed. The Comments field gives the reason:

|Comments message|Description|
|----------------|-----------|
|`*job name* job is already running` or `*job name* flow is already running`|The same job is still running and hasn't finished. Wait for it to finish.|
|`The Apple Business connection is not set up`|No active Apple Business connection with a credential exists. Create a connection. For details, see [Create the Apple Business connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/create-apple-business-connection.md).|

## Assets that the jobs check

|Type|Description|
|----|-----------|
|Included|Hardware assets that have a serial number and a model whose manufacturer name contains `apple`. The `com.sn_itam_common.apple_manufacturer_name` asset property holds this text, and an admin can change it.|
|Excluded|Assets with the status Retired or Missing, and assets excluded by Hardware Asset Management licensing.|

**Parent Topic:**[Hardware Asset Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/reference-hardware-asset-management.md)

