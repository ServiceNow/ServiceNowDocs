---
title: Application service candidates not appearing
description: Learn why the ML powered candidates list is empty or lacks an expected candidate. Check training status, resource count, entry-point use, not relevant fingerprints, and recalculation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/service-mapping/application-service-candidates-not-appearing.html
release: australia
product: Service Mapping
classification: service-mapping
topic_type: topic
last_updated: "2026-10-23"
reading_time_minutes: 1
breadcrumb: [Service Mapping reference, Service Mapping, ITOM Visibility, IT Operations Management]
---

# Application service candidates not appearing

Learn why the ML powered candidates list is empty or lacks an expected candidate. Check training status, resource count, entry-point use, not relevant fingerprints, and recalculation.

## Symptom

In the Service Mapping workspace, the **ML powered candidates** list shows no candidates or it doesn't show a candidate that you expect.

## Cause

Application fingerprint training isn't complete.

A readiness prerequisite isn't met.

## Resolution

## Procedure

1.  Navigate to **Workspaces** &gt; **Service Mapping**.

2.  Open the Application service readiness dashboard.

3.  In the Prerequisites status section, check which prerequisites aren't met.

    For what each prerequisite covers, see [Application service readiness dashboard in configurable workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/readiness-dashboard-ml.md).

4.  In the Application fingerprint training status report, confirm that training is complete.

    If training isn't complete, check the list again after training finishes.


## Cause

The candidate has fewer than 4 resources or more than 100 resources. The list shows only candidates that contain 4 to 100 resources.

## Cause

An existing service already uses all the entry points of the candidate. The list doesn't show candidates whose entry points are all in use.

## Resolution

## Procedure

1.  In the Service Mapping workspace, open the Mapped application services list.

2.  Check whether a service for the application already exists.

    If a service already exists, its entry points are in use, so the candidate doesn't appear in the list.


## Cause

The candidate contains a service fingerprint that is classified as not relevant, such as an endpoint security, management, or monitoring agent. The list doesn't show candidates that contain such fingerprints.

## Cause

The candidate is waiting for recalculation. The list hides a candidate until its recalculation finishes.

## Resolution

## Procedure

1.  Check the list again after a while.


**Parent Topic:**[Service Mapping reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/service-mapping-reference.md)

**Related topics**  


[Map service instances based on Automated Service Suggestions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/map-application-suggestion.md)

