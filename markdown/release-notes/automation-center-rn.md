---
title: Automation Center release notes
description: The ServiceNow Automation Center application helps you govern your end-to-end, multi-vendor automation life cycles from one place, and use real-time dashboards to measure automation health and prevent failures. See the following sections for release notes by version.This release turns off auto-onboarding of Automation Center catalog items by default and adds two properties that control the cleanup of leftover records. Many AI assets, such as generative AI skills and AI agents, are also turned off by default, but assets you actively use stay on.Migration Accelerator now supports Automation Anywhere alongside Blue Prism and UiPath.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/automation-center-rn.html
release: brazil
topic_type: topic
last_updated: "2026-10-05"
reading_time_minutes: 2
breadcrumb: [App development and low-code release notes, Product release notes]
---

# Automation Center release notes

The ServiceNow® Automation Center application helps you govern your end-to-end, multi-vendor automation life cycles from one place, and use real-time dashboards to measure automation health and prevent failures. See the following sections for release notes by version.

## About Automation Center

-   Manage your entire automation life cycle from a single workspace, from capturing ideas to tracking deployed automations.
-   Measure the value of your automations with dashboards that track time saved, cost savings, and return on investment.
-   Speed up delivery by standardizing how teams submit, review, and approve automation requests.

See  for more information.

## Activation and other requirements

-   **Activation information**

    Install the Automation Center application \(sn\_ac\) by requesting it from the ServiceNow® Store. The application includes demo data and installs related Automation Center Store applications and plugins if they aren't already installed. Installation requires the admin role. For more information, see .


**Parent Topic:**[App development and low-code release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/build-automate-rn-landing.md)

## Brazil Patch 4

This release turns off auto-onboarding of Automation Center catalog items by default and adds two properties that control the cleanup of leftover records. Many AI assets, such as generative AI skills and AI agents, are also turned off by default, but assets you actively use stay on.

### What's new

-   **Auto-onboarding of catalog items is turned off by default**

    When the `sn_ac.auto_onboarding_catalog_items` property is turned off, the Summary Configuration for Catalog item flow runs a cleanup. The cleanup deletes the attribute records \(`sn_ac_ci_attribute`\) that auto-onboarding left behind and that have no cost or time savings. The cleanup keeps records onboarded through Explorer and records that have cost or time savings. The cleanup runs in batches to keep each flow step within transaction limits.

    The following new system properties control batching:

    -   sn\_ac.onboarding\_cleanup.batch\_size: Number of onboarded attribute records that cleanup reads and processes in each batch. The value must be a positive integer. If the value isn’t valid, cleanup uses the default value of 500.
    -   sn\_ac.onboarding\_cleanup.max\_batches: Maximum number of batches that cleanup runs in a single execution. The value must be a positive integer. If the value isn’t valid, cleanup uses the default value of 50.

### What's changed

-   **Many AI assets are turned off by default**

    Starting with the December 2026 release, many AI assets \(generative AI skills, AI agents, agentic workflows, and AI specialists\) will be OFF by default. If you're actively using AI assets, those will remain ON after the upgrade. To turn on generative AI skills use the [AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-a-now-assist-skill.md). To turn on AI agents, agentic workflows, or AI specialists, use [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aias-landing.md).


## Brazil Patch 1

Migration Accelerator now supports Automation Anywhere alongside Blue Prism and UiPath.

### What's new

-   **Migration Accelerator now supports Automation Anywhere**

    Migration Accelerator enables the migration of Automation Anywhere automations along with Blue Prism and UiPath automations into ServiceNow RPA Hub, optimizing costs and minimizing effort.

    You can leverage Automation Anywhere, Blue Prism, and UiPath automations to generate reports and migrate them directly to the ServiceNow RPA Hub server.

    The Insights dashboard offers comprehensive information regarding the extent of manual intervention required to fully migrate automations to ServiceNow RPA Hub. It also highlights the added value that Migration Accelerator brings to business processes by enhancing their efficiency.


