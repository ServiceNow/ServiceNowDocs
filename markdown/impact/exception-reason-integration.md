---
title: Exception reason integration
description: You can synchronize exception reasons from non-production to Production instances after a record is created or updated.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/impact/exception-reason-integration.html
release: australia
topic_type: concept
last_updated: "2026-11-30"
reading_time_minutes: 1
breadcrumb: [Scan Engine integrations, Configuring Impact, Impact]
---

# Exception reason integration

You can synchronize exception reasons from non-production to Production instances after a record is created or updated.

When a developer creates or updates an exception reason on a non-production instance, the integration automatically propagates that change to the production instance. If production approvals are enabled, the exception reason enters a Requested state and triggers an approval workflow before taking effect. Approvers can review and act on exception reasons in production. Their decisions are reflected in the instance where the exception reason was created.

## Where to configure

-   On each non-production instance where you want exceptions approved in production, select **Enable approvals in production**.
-   On production, specify the approval group in the **Approval group\(s\)** field on the **Exception Reason** tab of Scan Engine Properties, in the **Exception Behavior** section. That group is notified when a new exception is raised.

## Approval workflow

When **Enable approvals in production** is selected in Scan Engine properties, the following workflow applies:

1.  A developer creates or updates an exception reason on the non-production instance.
2.  The exception reason is synced to production in a `Requested` state.
3.  A notification is sent to the configured approval group\(s\) in production, indicating that an exception reason requires their attention.
4.  After the request is approved or rejected, the status syncs back to the instance where the exception was raised.

## Prerequisites

-   Complete My SN Instances registration. See [Register your instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/impact/register-your-instance.md).
-   Configure Authentication. See [Configure the Basic authentication method](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/impact/configure-basic-auth-method.md) or [Configure the OAuth authentication method development instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/impact/configure-oauth-auth-method.md). If you use OAuth, configure both the development and production instances.
-   Role required: `sn_se.scan_engine_admin`.

-   **[Sync exception reasons](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/impact/syncing-exception-reasons.md)**  
Configure the Exception reason integration to automatically synchronize exception reasons between your non-production and production instances.

**Parent Topic:**[Scan Engine integrations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/impact/instance-integration-scan-engine.md)

