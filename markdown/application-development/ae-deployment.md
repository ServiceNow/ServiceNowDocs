---
title: Deploying what you built with Autonomous Engineer
description: When all work items are complete, Autonomous Engineer generates an update set that you export and move through the standard ServiceNow deployment process.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/ae-deployment.html
release: australia
topic_type: concept
last_updated: "2026-12-03"
reading_time_minutes: 4
keywords: [Autonomous Engineer, deployment, update sets, App Repository, App Engine Management Center, ReleaseOps]
breadcrumb: [Use, Autonomous Engineer, Agentic development on the ServiceNow AI Platform, Building applications]
---

# Deploying what you built with Autonomous Engineer

When all work items are complete, Autonomous Engineer generates an update set that you export and move through the standard ServiceNow deployment process.

## Workflow for deployment

Autonomous Engineer generates a single batch update set for the plan when all work items reach a complete state. First, export the update set from the plan dashboard. Then deploy it to a test environment for user acceptance testing, or promote it to production using your standard ServiceNow deployment process.

**Important:** Changes are isolated until you explicitly deploy and install the application. In ServiceNow Studio, changes are tracked in update sets and promoted when you move the update set between instances.

## Deployment methods for Autonomous Engineer

Autonomous Engineer supports update sets and application packaging for moving apps from development to production.

-   Pack update sets into scoped applications for easier transport and installation across instances, for example using Application Repository \(AppRepo\). For more information, see [ServiceNow application repository](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/application-repository-self-hosted/app-repo.md).
-   For information on update sets for Autonomous Engineer, see [Update sets and Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-update-sets.md).
-   For more information on System Update Sets, see [System update sets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/system-update-sets/system-update-sets.md).

## Options for moving apps through instances

After you create an app using Autonomous Engineer, you have the following options to move the app to the test instance.

1.  Wrap the entire scoped application in an update set. The workflow is as follows:
    1.  Go to the **Custom Applications** list, select an app and swap to its scope.
    2.  Convert the app to AppRepo.
    3.  Publish the update set with demo data.
    4.  Put the update set in a deployment request for ReleaseOps, or follow your standard update set process for deployment.
2.  Publish the app to AppRepo:
    -   Scoped apps and apps that are ready for testing can be published to the AppRepo for distribution across environments.
    -   After an app is in AppRepo, you can move it through a ReleaseOps pipeline. If ATF tests are included in the pipeline, they automatically run.
    -   Register and entitle apps before publishing.

## Additional deployment tools

The ServiceNow AI Platform has additional deployment tools that include the following tools:

-   App Engine Management Center \(AEMC\):
    -   After developing an app, submit it to AEMC for governance checks.
    -   AEMC validates ACLs, roles, and compliance settings before deployment.
    -   Use ReleaseOps pipelines to move apps through environments with ATF tests and approval gates.
    -   AEMC provides dashboards for monitoring deployments and managing app versions throughout the lifecycle.
    -   For more information on AEMC, see [Using the App Engine Management Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/app-engine-studio/monitor-requests-using-aemc.md).
-   ReleaseOps:
    -   Move changes from development to production through multiple instances using customizable playbooks.
    -   Automate preview, commit, and validation of update sets before deployment.
    -   Run Automated Test Framework \(ATF\) tests as part of the pipeline to validate quality.
    -   Deploy changes immediately or schedule releases for controlled rollouts.
    -   Enforce checks, scans, and approvals before production deployment.
    -   For more information on ReleaseOps, see [ReleaseOps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/releaseops/releaseops-landing.md).
-   ServiceNow SDK:
    -   Use the ServiceNow SDK to move applications to and from your instance to your local machine. You can integrate the ServiceNow SDK with your off-instance CI/CD process if you have one.
    -   Install the ServiceNow SDK locally and use the command line interface \(CLI\).
    -   Authenticate to a ServiceNow instance from the ServiceNow SDK.
    -   Push to or install an application on the authenticated instance from your local environment.
-   Automated Test Framework \(ATF\)
    -   Tests can be generated by Build Agent and executed in ServiceNow Studio or ServiceNow IDE to confirm functionality after changes.
    -   For more information on ATF, see [Automated Test Framework \(ATF\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/automated-test-framework-atf/atf-landing-page.md).

**Parent Topic:**[Using Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-using-autonomous-engineer.md)

