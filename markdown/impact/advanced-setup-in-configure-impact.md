---
title: Complete the advanced setup in Configure Impact
description: Extend role access, fine-tune scanning, connect other instances, and improve success metric accuracy after you complete the basic setup for Impact.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/impact/advanced-setup-in-configure-impact.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 3
breadcrumb: [Configure Impact, Configuring Impact, Impact]
---

# Complete the advanced setup in Configure Impact

Extend role access, fine-tune scanning, connect other instances, and improve success metric accuracy after you complete the basic setup for Impact.

## Before you begin

Role required: admin

## About this task

The navigation panel in Configure Impact displays the **Advanced setup** group of configuration items for the following settings:

-   Give more of your team access
-   Customize platform health settings
-   Connect your instances
-   Improve your success metric accuracy
-   Activate Otto for Impact

## Procedure

1.  Give more of your team access by assigning Impact roles.

    You can assign users to various roles listed on the **Core team** tab. The page also lists the removal instructions that are unique to each role. On the **Stakeholders and partners** tab, assign users to the listed roles. The page also displays the access rights for each role.

    **Note:** App Admin assignments on this page stay in sync with the Assign an Impact App Admin configuration step in Basic setup.

2.  Customize Platform Health settings to change how scans run and how findings are handled.

    Settings start with recommended defaults. Open a category tab to change how scans run, how technical debt is calculated, and how findings are handled. On the **Scanning** tab, you configure:

    -   when scheduled scans run and which records they include
    -   whether real-time findings block saving a record
    -   how update sets are scanned
    -   whether definitions can apply to specific instances
    See [Scan Engine properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/scan-engine-properties-overview.md) for details.

    **Note:** The **Findings** tab contains settings specific to **Exception management** and **Technical debt**. The **Integrations** tab contains settings for **User story integration** and **App Engine Studio and Management Center**. Each section can be reset to its defaults.

3.  Connect your instances to sync custom definitions.

    Connecting your other instances lets you sync custom definitions, centralize exception management in production, create user stories from findings, and scan custom app development processes. Several platform health settings stay locked until at least one instance is connected. Select **Add instance** to connect an instance. See [Scan Engine integrations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/instance-integration-scan-engine.md) for details.

4.  Improve your success metric accuracy by configuring the data each metric relies on.

    Impact tracks success metrics to show how your ServiceNow products deliver business results. Some of these metrics use estimates until you configure the data they depend on. This page lists those metrics and links to the setup each one needs, so the numbers reflect your organization's actual performance. Only users with the admin role can complete this setup.

    Enable Value Management data by configuring [Configure an estimated data definition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/value-library/configure-estimated-data-definition.md). To configure Value Management data, you need one of these roles: admin, pa\_power\_user, pa\_admin, or pa\_data\_collector.

5.  Activate Otto for Impact by turning on selective AI skills and AI agents from the available toggles.

    Manage all the AI settings using the given **AI Admin Hub** link.


## Result

In the navigation panel, a check mark appears next to each configured item. On the Configuration Summary page, the Advanced setup card shows how many of its items are configured. Each configured item appears in the configuration activity list.

**Parent Topic:**[Configure Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/use-impact-setup-hub.md)

**Related topics**  


[Configure Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/use-impact-setup-hub.md)

[Enable AI in Configure Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/enable-ai-level-configure-impact.md)

[Complete the basic setup in Configure Impact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/basic-setup-in-configure-impact.md)

