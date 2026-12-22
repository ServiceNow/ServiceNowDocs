---
title: Enable Mutual Transport Layer Security protocol \(mTLS\) on an instance
description: If your instance has mTLS disabled, you can enable mTLS using a Service Catalog item.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/releaseops/enable-mtls-on-instance.html
release: brazil
product: ReleaseOps
classification: releaseops
topic_type: task
last_updated: "2026-12-03"
reading_time_minutes: 1
breadcrumb: [Configure, ReleaseOps, Run, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Enable Mutual Transport Layer Security protocol \(mTLS\) on an instance

If your instance has mTLS disabled, you can enable mTLS using a Service Catalog item.

## About this task

Mutual Transport Layer Security protocol \(mTLS\) is a secure, certificate-based authentication scheme where the server and client mutually authenticate each other. ReleaseOps uses mTLS to establish trust between instances. mTLS is automatically enabled and runs when you install ReleaseOps. On some instances, mTLS is turned off, and you must manually enable mTLS on the instance to use ReleaseOps. For more information about mTLS, see [KB2337016](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB2337016).

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **Datacenter Instance** &gt; **Service Catalog** &gt; **Instances** &gt; **Set instance into TLS mode with restart**.

2.  In the **Select Instance** field, select the instance to enable mTLS on.

3.  If you have a change number to associate with this request, enter it in the **Change Number** field.

    If you don't enter a change number, the system creates one when you submit the catalog item.

4.  If you want to specify a batch size for processing this request, enter a number in the **Concurrent Executions Override** field.

    If you don't enter a number, the batch size is calculated based on your instance type, such as production or non-production.

5.  If needed, select the check box for any additional mTLS options.

    |Choice|Description|
    |------|-----------|
    |**ADC&gt;App \(Inbound TLS; Client facing mTLS\)**|Enables encryption between the ADC load balancer and your app nodes. This option is required and is read-only.|
    |**App&gt;DB \(end-to-end LS\)**|Enables encryption between your app nodes and the Postgres database your instance uses.|
    |**Restart app nodes gracefully**|Waits for running jobs on each app node to finish before restarting that node. Select this option to avoid interrupting work in progress, such as scheduled jobs, imports, or deployments.|

6.  Select **Order Now** to launch the workflow that enables mTLS on your instance.

    A change request is created, and each app node on the instance restarts to apply the new settings.

7.  Wait for the request to be fulfilled.


## Result

mTLS is enabled on your instance.

## What to do next

Repeat this procedure for each instance in your pipeline that has mTLS disabled.

**Parent Topic:**[Configuring ReleaseOps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops/configuring-releaseops.md)

