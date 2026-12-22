---
title: Install ReleaseOps
description: Install ReleaseOps from the ServiceNow Store for the first time.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/releaseops/install-releaseops.html
release: brazil
product: ReleaseOps
classification: releaseops
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [ReleaseOps, deploy changes, update sets, pipeline, ATF, schedule a release, deployment request, deployment analyzer]
breadcrumb: [Configure, ReleaseOps, Run, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Install ReleaseOps

Install ReleaseOps from the ServiceNow Store for the first time.

## Before you begin

Role required: admin

Because ReleaseOps involves a multi-instance ecosystem, you must complete this procedure on each instance in your ReleaseOps ecosystem \(for example, development, test, and production\).

ReleaseOps uses Mutual Transport Layer Security protocol \(mTLS\) to establish a secure connection between ServiceNow infrastructure and your instances. When you install ReleaseOps, mTLS is automatically enabled and a rolling restart of your instance's application nodes occurs. On some instances, mTLS is turned off, preventing the automatic mTLS activation and rolling restart. If your instance has mTLS turned off, you can submit a catalog item to enable mTLS. For more information, see [Enable Mutual Transport Layer Security protocol \(mTLS\) on an instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops/enable-mtls-on-instance.md).

## Procedure

1.  Open the [ServiceNow Store](https://store.servicenow.com/store) website.

2.  In the **Search** bar, enter `ReleaseOps` and select enter or return on your keyboard.

3.  Select the ReleaseOps tile.

4.  Select **Get**.

5.  Sign in with your ServiceNow user ID.

6.  Run the installation on your instance, and accept all of the plugins.

    For more information about installing a ServiceNow® Store application on your instance, see [Install an application or plugin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/installing-applications-in-application-manager.md).


## Result

ReleaseOps is installed on your instance.

**Parent Topic:**[Configuring ReleaseOps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops/configuring-releaseops.md)

