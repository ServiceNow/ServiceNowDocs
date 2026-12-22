---
title: Impact release notes
description: ServiceNow Impact is built on the ServiceNow AI Platform and combines customized service with a digital interface to provide tailored recommendations and guidance. Impact was enhanced and updated in the Brazil release. See the following sections for release notes by version. Impact application v13.0.2 adds a simplified configuration page, activation and setup accelerators, and Value Management and Platform Health updates.Version 12.2.0 introduces new accelerators to support Impact and manage machine identity security along with updates to monitoring and managing instance health.Version 12.0.0 introduces a new Setup Hub onboarding experience, multi-participant maturity assessments, Scan Engine performance improvements, and Business Value Management enhancements.Version 11.0.0 introduces standalone product adoption functionality, new Accelerators across multiple domains, Scan Engine API and exception workflow enhancements, and Business Outcomes improvements. It also retires legacy Accelerators and Impact Health Diagnostics.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/impact-rn.html
release: brazil
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 9
keywords: [Machine Identity Console, Value measurement, Scan Engine access]
breadcrumb: [Product release notes]
---

# Impact release notes

ServiceNow® Impact is built on the ServiceNow AI Platform and combines customized service with a digital interface to provide tailored recommendations and guidance. Impact was enhanced and updated in the Brazil release. See the following sections for release notes by version.

## About Impact

-   Achieve success your way with tailored resources, driving outcomes aligned to your business priorities.
-   Accelerate business outcomes faster with AI Control Tower, reducing time to measurable impact.
-   Adopt ServiceNow products and AI innovations rapidly, ensuring your team moves at the speed of transformation.
-   Maximize your ServiceNow investment, proving its value to stakeholders through measurable adoption and outcomes.
-   Improve platform health with proactive guidance, keeping your instance optimized and future-ready.

See [Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/impact-landing-page.md) for more information.

## Activation and other requirements

-   **Activation information**

    Install Impact by requesting it from the ServiceNow Store. Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

-   **Upgrade information**

    Impact configuration requires a sequence of tasks in a unified registration process. See [Configuring Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/configuring-impact-platform.md).


**Parent Topic:**[Product release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/new-features-changes.md)

## December 2026 \(v13.0.2\)

Impact application v13.0.2 adds a simplified configuration page, activation and setup accelerators, and Value Management and Platform Health updates.

### What's new

-   **[Latest Accelerators by release](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/new-accelerators-australia-release.md)**

    Impact now includes an accelerator that delivers tailored product demonstrations and another that helps you connect the Impact Store App to Service Exchange.

    This release includes the following accelerators:

    -   Accelerate comprehension and adoption of your purchased products through persona-based demonstrations aligned to your business goals and use cases with Product Activation Demo.
    -   Connect your Impact Store App to Service Exchange through a guided, screen-share setup session with Setup Your Impact App.

-   ****

    Configuration Console provides guided configuration for AI, basic setup, and advanced setup in Impact. It also tracks progress for each setup level and records details about configuration activity.

    Impact Content Delivery is a new app that delivers new and updated Accelerator content to Impact. It installs automatically with Impact, so there's no separate download, and it can't be uninstalled separately.

    -   **Automatic delivery:** For commercial customers, it installs as a ServiceNow Managed app. New and updated accelerators are added automatically as the app updates, so you don't need to manually upgrade the other Impact apps.
    -   **Your control:** Automatic updates are on by default. You can turn them off on the **Get Accelerators and expert guidance** page in Configure Impact.
    -   **Manual option:** For customers in GCC and other regulated environments, the app installs as a regular \(non-managed\) app. These customers, and customers who turn off automatic updates, get new accelerators by updating the Impact Accelerator application from the Impact Store.

### What's changed

-   ****

    The Jumpstart Your AI Control Tower: Foundations accelerator is renamed Super Intelligence Control Tower, and its content is updated.


-   ****

    The Jumpstart Your AI Control Tower: Lifecycle accelerator is renamed Jumpstart Your Super Intelligence Control Tower: AI Lifecycle, and its content is updated.

-   **Platform Health**



    -   Resolved findings are no longer double-counted when several scans run in one day, and on-demand scans no longer overwrite your health score. Dashboards show definition names instead of IDs, show where their data comes from, and work with all supported date formats.
    -   Deactivating a definition clears its findings, and each resolved finding records who resolved it and when.
    -   Delta scans respect your **Scan Non-Configuration Records** setting, and stuck batches no longer stall a scan.
    -   Scans report status accurately, and scan results show the start time and progress.
-   ****

    All Scan Engine users can view exception reasons linked to production scan results, and exceptions map to their findings. Team leads with approver rights can approve or reject exceptions from their dashboard.

-   ****

    You can now store Jira credentials in Scan Engine properties by using a shared service account, and longer API tokens are supported. Property labels and helper text now explain what each setting does.


### What's deprecated or removed

-   **Accelerators retired in this release**

    The CoEI Maturity Assessment and Jumpstart Your ServiceNow Otto for Document Intelligence accelerators are retired.


## November 2026 \(v12.2.0\)

Version 12.2.0 introduces new accelerators to support Impact and manage machine identity security along with updates to monitoring and managing instance health.

### What's new

-   **[Latest Accelerators by release](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/new-accelerators-australia-release.md)**

    ServiceNow Impact now includes an accelerator that introduces you to the Impact Store App and another that helps build knowledge of Machine Identity Security.

    This release includes the following:

    -   Turn insights into action by using value measurement, product adoption, and consumption data to identify meaningful next steps with Introduction to the Impact App.
    -   Govern non-human identities using the Machine Identity Console and Machine Identity Access Controls with Jumpstart Your Machine Identity Security.

### What's changed

-   **[Monitor and manage instance health](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/scan-engine-overview.md)**
    -   Assign Scan Engine access with default user groups. Scan Engine now installs with five groups, Scan Engine User, Admin, Read User, Exception Approver, and Code Fix User. You can grant access after installation without creating groups manually.
    -   Grant Otto Code Fix access within a group. The Code Fix User group provides Code Fix capabilities for Scan Engine findings, along with scan execution, rescanning, and viewing scan results and findings.
    -   See the same Platform Health score in every view. The Executive, Team Lead, and Platform Owner dashboards now apply the same rounding to the score, so the value matches wherever you view it.

### What's deprecated or removed

-   **Accelerators retired in this release**

    LSD Maturity Assessment, Jumpstart Your Success Dashboard, TuneUp Your Virtual Agent-Assessment, TuneUp Your Virtual Agent-NLU, TuneUp Your Virtual Agent-Performance Monitoring

-   **Role removed from entitlements**

    The role Customer Success Manager\(CSM\) has been removed from the entitlements for Guided and Total customers.


## October 2026 Store \(v12.0.0\)

Version 12.0.0 introduces a new Setup Hub onboarding experience, multi-participant maturity assessments, Scan Engine performance improvements, and Business Value Management enhancements.

### What's new

-   **[Configure Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/use-impact-setup-hub.md)**

    Configure Impact through an interactive Setup Hub UI that replaces the previous linear guided setup. Setup progress persists across upgrades.

-   **[Latest Accelerators by release](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/new-accelerators-australia-release.md)**

    ServiceNow Impact now includes new self-service maturity assessment accelerators that help customers evaluate their maturity across key domains. With this release you can:

    -   generate prioritized action plans with domain-specific tasks, assigned owners, and completion criteria aligned to business priorities
    -   address the identified gaps
-   **[Value management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/impact-in-platform-business-outcomes.md)**
    -   Use the Impact Product Console to view and customize estimated data definitions switch any estimated metric to real, verified data, connected directly to Manage Objectives and Outcomes.
    -   Configure an Estimated data definition using a two step flow. The first step explains the current approximation and what you're about to change. The second step maps the metric to the Performance Analytics indicator and updates the metric status from Not configured to Configured.
    -   Map Tier 1 and Tier 2 groups and apply the mapping across IT Service Management, Customer Service Management, and HR Service Delivery metrics. Adding or removing a group from any product updates the mapping for all products.
    -   Track an outcome that uses an Estimated data definition only after you configure its definition in the Impact Store App Store App and enable Service Exchange.

### What's changed

-   **[Maturity assessment questionnaires](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/maturity-assessment-questionnaire.md)**

    Defects and UI improvements are resolved across all assessment steps, including Overview, Assess, Review, Prioritize, and Action Plan. Additional UI changes include:

    -   Domain categories in the Assess Maturity questionnaire display in a reorganized layout with updated task labeling for clearer navigation during assessments.
    -   The target-setting step in the Prioritize and Target decision table uses a consolidated decision table with an improved UI for specifying target values.
-   **[Platform Health](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/platform-health-idi.md)**

    On-demand definition scans complete in under one minute on average per instance, reducing wait times for Scan Engine operations.


-   **[Manage objectives and outcomes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/manage-objectives-and-outcomes.md)**
    -   Explore improved outcomes for CSM and HR Service Delivery, built on current ServiceNow platform capabilities with updated data instrumentation and calculation logic.
    -   Find all Impact Value Management \(IVM\) data collection apps in one place, grouped by product line, on both the Impact Store App and Impact Delivery Instance.

## September 2026 store \(v11.0.0\)

Version 11.0.0 introduces standalone product adoption functionality, new Accelerators across multiple domains, Scan Engine API and exception workflow enhancements, and Business Outcomes improvements. It also retires legacy Accelerators and Impact Health Diagnostics.

### What's new

-   **[Product adoption](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/product-adoption.md)**

    Access core product adoption functionality, capabilities map and product adoption roadmap, without connecting to Service Exchange.

    -   View the capabilities map with a list of capabilities and their entitlement status. You can also edit the usage status manually for relevant capabilities.
    -   Create product adoption roadmaps using templates or manually, and manage capabilities for those new product adoption roadmaps.
    -   Receive a consistent message when functionality is limited by unavailable status or inability to edit existing product adoption roadmaps until Service Exchange connects with Guided Setup.
-   **[Latest Accelerators by release](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/new-accelerators-australia-release.md)**
    -   Accelerate AI adoption and time to value by generating complete applications, surfacing automation opportunities, measuring AI investment impact, and migrating Virtual Agent topics.
    -   Reduce onboarding friction and technical risk by orienting teams to scoped app development and enabling secure, integration-free access to external data sources. Activate Field Encryption Enterprise as a core part of your Vault Suite security strategy.
    -   Strengthen your governance foundation by structuring your CSDM data model, establishing sound IRM Entity Framework design, managing your demand pipeline, and improving Knowledge Management process maturity.
-   **[Platform Health](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/platform-health-idi.md)**
    -   Call the Scan Engine API to provide trigger scans on demand, check scan status and results, and integrate findings into pipeline approval gates.
    -   Use exception approval workflows with explicit **Save Draft** and **Submit** actions.
    -   Use configurable exception reason scope controls.
-   **[Value management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/impact-in-platform-business-outcomes.md)**
    -   View the same product line label in the Impact Delivery Instance as in the Impact Store Application for the same product. For example, IT Service Management instead of ITSM. Both legacy and current models in the Impact Delivery Instance now map to the correct product line taxonomy.
    -   Filter outcomes by version using the new Outcome version filter, available on the Objectives &amp; Outcomes landing page and the Outcome Insights page in Impact Delivery Instance.

### What's changed

-   **[Accelerator catalog](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/accelerator-catalog.md)**
    -   Success Readiness Assessment changed to Success Foundation Review.
    -   UX Accelerators moved from Architecture to the Technical sub-catalog.
    -   AI Readiness Assessment moved from Architecture to the Technical sub-catalog.
    -   Tuneup Your IT Asset Management changed to Tuneup Your ITSM Asset Management.
    -   Jumpstart Your App Engine changed to Jumpstart Your App Deployment Governance.
-   **[Platform Health](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/platform-health-idi.md)**
    -   Exception workflows in update set scans provide multiple governance improvements.
    -   Assign a dedicated exception approver role for governance separation.
    -   Control which finding levels are eligible for exception reasons, as an instance administrator.
    -   Access update set origin tracking on all scan findings.
    -   View the captured update set data that contains the violating code whenever a full or delta scan runs and produces a finding.
    -   Full-scan scope updates so only definitions explicitly configured for single-finding-per-table scanning are included.
    -   The Scan Engine Properties page now displays a dedicated warning when the company code is unset, with a link to the system property for resolution.
-   **[Value management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/impact-in-platform-business-outcomes.md)**

    Access Hardware Asset Management \(HAM\) and Software Asset Management \(SAM\) functionality through a single, unified ITAM app, grouped under IT Asset Management. All previously collected data and configuration is carried over with no manual reinstallation, reconfiguration, required during the upgrade.


### What's deprecated or removed

-   **Accelerators retirement**

    Jumpstart Your Virtual Agent, Jumpstart Your Natural Language Understanding \(NLU\), Jumpstart Your Multi-Lingual Virtual Agent, Jumpstart Your Issue Auto Resolution, and Jumpstart Your CSDM - Crawl technical Accelerators are no longer available.

-   **Impact Proactive Code Check**

    Impact Proactive Code Check/Health Diagnostics UI artifacts, navigation entries, and background jobs are being removed. Ensure your customizations don't depend on Impact Health Diagnostics navigation or diagnostics-specific tables.


