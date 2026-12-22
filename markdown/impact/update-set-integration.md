---
title: Configure update set integration
description: Synchronize update set scan results from the development instance to the production instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/impact/update-set-integration.html
release: brazil
topic_type: task
last_updated: "2026-11-09"
reading_time_minutes: 1
breadcrumb: [Deployment and synchronization integrations, Scan Engine integrations, Activate Scan Engine and review settings, Guided Setup \(Legacy\), Configuring Impact, Impact]
---

# Configure update set integration

Synchronize update set scan results from the development instance to the production instance.

## Before you begin

My SN Instances registration and authentication must be complete. See [Register your instance in My SN Instances](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/register-your-instance.md).

Roles required: `sn_se.scan_engine_user` for the scanning user, or `sn_se.scan_engine_admin` if that user also manages definitions. The account that receives the summary sync requires `sn_se.internal_rest_integration`.

## Procedure

1.  Navigate to **All** &gt; **Impact** &gt; **Configuration** &gt; **Scan Engine Properties**.

2.  Select the **Update Set Scanning** properties tab.

3.  Select **Enable update set summary scan synchronization** on the development instance.

    The setting is read-only on production.


## Result

Update set scan results from the development instance sync to the production instance, so you can check results in production.

**Parent Topic:**[Deployment and synchronization integrations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/deployment-sync-integrations.md)

**Related topics**  


[Configure AES/AEMC integration properties]()

