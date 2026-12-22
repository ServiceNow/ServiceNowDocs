---
title: Configuring ReleaseOps
description: Configure ReleaseOps to move changes from development to testing to production.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/releaseops/configuring-releaseops.html
release: brazil
product: ReleaseOps
classification: releaseops
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 3
keywords: [ReleaseOps, deploy changes, update sets, pipeline, ATF, schedule a release, deployment request, deployment analyzer, configure releaseops, install releaseops, large scale deployment ServiceNow]
breadcrumb: [ReleaseOps, Run, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Configuring ReleaseOps

Configure ReleaseOps to move changes from development to testing to production.

## Guided setup

Starting with version 1.2.1 of ReleaseOps, you can complete initial configuration with ReleaseOps guided setup. Use the following procedure to complete ReleaseOps configuration using guided setup:

1.  [Install ReleaseOps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops/install-releaseops.md) on each instance that participates in your ReleaseOps ecosystem.
2.  [Complete ReleaseOps guided setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops/complete-guided-setup.md).
3.  [Create a custom pipeline](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops/create-release-ops-pipeline.md) to add additional instances and playbook activities tailored to the unique needs of your organization.
4.  [Set Automated Test Framework \(ATF\) code coverage](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops/set-atf-code-coverage-threshold.md) to enhance the efficacy of your ATF test suites.

## Manual setup

You can also complete ReleaseOps configuration manually for more complex setup scenarios, and if you need to make additional changes to your ReleaseOps ecosystem after initial configuration. Use the following procedure to complete ReleaseOps manual setup:

1.  [Configure multi-instance management for instances using ReleaseOps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops/configure-mif.md).
2.  [Install ReleaseOps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops/install-releaseops.md) on each instance that participates in your ReleaseOps ecosystem.
3.  [Complete ReleaseOps manual setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops/configure-new-releaseops-ecosystem.md).
4.  [Create a custom pipeline](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops/create-release-ops-pipeline.md) to add additional instances and playbook activities tailored to the unique needs of your organization.
5.  [Set Automated Test Framework \(ATF\) code coverage](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops/set-atf-code-coverage-threshold.md) to enhance the efficacy of your ATF test suites.

## Mutual Transport Layer Security protocol \(mTLS\)

ReleaseOps uses Mutual Transport Layer Security protocol \(mTLS\) to establish a secure connection between ServiceNow infrastructure and your instances. When you install ReleaseOps, mTLS is automatically enabled and a rolling restart of your instance's application nodes occurs. On some instances, mTLS is turned off, preventing the automatic mTLS activation and rolling restart. If your instance has mTLS turned off, you can submit a catalog item to enable mTLS. For more information, see [Enable Mutual Transport Layer Security protocol \(mTLS\) on an instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops/enable-mtls-on-instance.md).

-   **[Install ReleaseOps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops/install-releaseops.md)**  
Install ReleaseOps from the ServiceNow Store for the first time.
-   **[Enable Mutual Transport Layer Security protocol \(mTLS\) on an instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops/enable-mtls-on-instance.md)**  
If your instance has mTLS disabled, you can enable mTLS using a Service Catalog item.
-   **[Complete ReleaseOps guided setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops/complete-guided-setup.md)**  
Starting with version 1.2.1 of ReleaseOps, guided setup helps to make the initial configuration of ReleaseOps easier. Follow the steps in guided setup to begin using ReleaseOps quickly.
-   **[Complete ReleaseOps manual setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops/configure-new-releaseops-ecosystem.md)**  
Complete ReleaseOps manual setup to configure a new ReleaseOps ecosystem using the sample pipelines and playbooks.
-   **[Configure multi-instance management for instances using ReleaseOps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops/configure-mif.md)**  
Manage the multi-instance configurations to enable access across instances in your ReleaseOps ecosystem.
-   **[Create a custom pipeline](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops/create-release-ops-pipeline.md)**  
Create a custom pipeline to move changes from your development environment to production \(or your target instance\) by duplicating one of the ReleaseOps sample playbooks.
-   **[Instances in ReleaseOps configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops/instances-in-releaseops-configuration.md)**  
Learn about the different types of instances in ReleaseOps configuration.
-   **[Set Automated Test Framework \(ATF\) code coverage](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops/set-atf-code-coverage-threshold.md)**  
Define what percentage of code coverage results in Automated Test Framework \(ATF\) test failure tasks that require remediation.
-   **[Configure release lifecycle documentation AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops/configure-release-lifecycle-documentation-ai-agent.md)**  
Configure the release lifecycle documentation AI agent to start automating your app governance tasks.

**Parent Topic:**[ReleaseOps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/releaseops/releaseops-landing.md)

