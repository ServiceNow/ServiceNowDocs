---
title: ReleaseOps release notes
description: The ServiceNow ReleaseOps application enables you to deploy and validate code from development to production in your ServiceNow environments. See the following sections for release notes by version.ReleaseOps was updated in the December 2026 release to address issues and defects.ReleaseOps was enhanced and updated in the October 2026 release to enable the assessment of deployment requests independently of a release.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/releaseops-rn.html
release: brazil
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [App development and low-code release notes, Product release notes]
---

# ReleaseOps release notes

The ServiceNow® ReleaseOps application enables you to deploy and validate code from development to production in your ServiceNow environments. See the following sections for release notes by version.

## About ReleaseOps

-   Deploy update sets and published apps reliably through a structured retrieve, preview, and commit workflow.
-   Automate code movement across instances with pipelines that enforce your organizations' governance rules and standards.
-   Detect potential deployment issues early using built-in deployment analysis tools.
-   Integrate Instance Scan, Automated Test Framework \(ATF\), and Change Management directly into the deployment process.
-   Schedule releases for routine updates or trigger on-demand releases to fast-track patches and hotfixes.
-   Resolve deployment issues efficiently with auto-generated deployment tasks that are assigned to the right stakeholders.

See [ReleaseOps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops-landing.md) for more information.

## Activation and other requirements

-   **Activation information**

    Install ReleaseOps by requesting it from the ServiceNow Store. Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

-   **Additional requirements**

    ReleaseOps is not supported in regulated environments or on-premise. Check your entitlements to determine whether you have access to ReleaseOps.


**Parent Topic:**[App development and low-code release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/build-automate-rn-landing.md)

## December 2026

ReleaseOps was updated in the December 2026 release to address issues and defects.

### What's new

-   **[Banner indicating ReleaseOps configuration issue detected](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/enable-mtls-on-instance.md)**

    ReleaseOps now displays a banner on the deployment controller when Mutual Transport Layer Security protocol \(mTLS\) is disabled on the controller or on any connected deployment instances. To resolve the issue, enable mTLS on each affected instance in your ReleaseOps pipeline.


### What's changed

-   **[Reconcile a deployment task](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/reconcile-deployment-task.md)**

    Work notes for preview problems display correctly. This issue is related to PRB2082193.

-   **[Configure multi-instance management for instances using ReleaseOps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/configure-mif.md)**

    Trust profiles are maintained for deployment instances after upgrades. This issue is related to PRB2141883.


## October 2026

ReleaseOps was enhanced and updated in the October 2026 release to enable the assessment of deployment requests independently of a release.

### What's new

-   **[Create a deployment request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/create-a-new-deployment-request.md)**

    Begin assessing deployment requests before having to create or select a release. As some assessments can take much longer than the time needed for a release, this feature enables you to start assessments early and speed up your time to deployment.


