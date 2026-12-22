---
title: Set up an application with Setup Agent
description: Implement the following steps to set up a specific application or plugin with Setup Agent on your instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/ia-setup-apps.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Administer, Setup Agent, Get started, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Set up an application with Setup Agent

Implement the following steps to set up a specific application or plugin with Setup Agent on your instance.

## Before you begin

Before performing this task, you must install Setup Agent application either from [ServiceNow store](https://store.servicenow.com/store/app/9d063fc34704cf10f43984f8736d43b5) or from the prompt on the Admin Home page.

This application is available to all users with Foundation SKUs for ITSM, CBS, ITOM, Employee Slate and ESM, and Pro+ SKUs for Simplified ITSM, ITOM and HRSD.

**Note:** Setup Agent supports tiered SKUs \(Advanced and Prime\) for ITOM, Simplified IT Service Management, HAM and CBS, including entitlement-driven flows and experiences.

Role required: admin

## Procedure

1.  Navigate to your Admin Home page on your instance.

    The system dynamically renders application and plugin cards based on your admin entitlement status.

    \[Omitted image "ia-install.png"\] Alt text: Screenshot showing the dynamically rendered apps and plugins tiles

    The image shows only a sample set of products. Available products may change as new products are added in future releases. The products displayed in Product Hub depend on the entitlements available for your instance.

    The Impact product card is pinned as the first card and displays the Set Up First indicator. Before Impact is installed, the card displays **Install**. After the installation is complete, the button changes to **Configure**.

    **Note:** If you use an earlier version of Admin Center, see [Install AI plugins in AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/install-now-assist-feature-plugins.md) for installation information about ServiceNow Otto. In the latest version of Admin Center, the ServiceNow Otto card appears in the Manage your products section.

    **Note:** The Manage your products section is expanded by default. You can collapse it if required.

2.  Select a specific product family card in the Manage your products section to start the setup process.

    **Note:** For Impact, select **Install** from the product card to install Impact. After the installation is complete, the button changes to **Configure**.

    The Product Hub page for the selected product family shows up.

3.  Select **Start setup** from Option 1.

    \[Omitted image "ia-itsm-setup.png"\] Alt text: Screenshot showing Simplified ITSM set up flow

    **Note:** This step is not applicable for all product families. The above UI is visible only for specific product families that are being set up for the first time.

    The detailed Product Hub page for the selected product shows up. You can see the list of app bundles that needs to be installed.

    The Product Hub page displays a single product tier based on entitlements, using a descending order to show the highest tier when multiple tiers are available. For example, if both Foundation and Advanced tiers are installed for Simplified ITSM, only the Advanced tier is displayed. Under the Not installed section, only apps associated with the Advanced tier entitlement are shown. At the Product Hub level, the tiering approach can be configured as either Tiered or All Active Resources. For example, ITSM and CBS use the Tiered approach, while ITOM uses the default \(All Active Resources\) approach.

    \[Omitted image "ia-tier-approach.png"\] Alt text: Screenshot showing tiered approach by ITSM

4.  Select **Upload batch** from Option 2.

    This step is applicable only if you are setting up ITSM from another ServiceNow instance. See [Manage update set for Setup Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ia-update-set.md) for more information.

5.  Select the install icon next to the app bundle mentioned under the Not installed tab to start the installation process of the specific app bundle.

    For applications included in a suite, the installation process uses the default suite version to determine compatible application versions. The installation dialog displays the selected suite version, the applications included in that version, and their installation status. Review the information and select **Install** to proceed.

    You can also see the information about the app bundles that have either been installed or have available updates under the Installed and Updates available tabs.

    Once the app bundle is installed, it moves under the Installed tab.

    **Note:** In case of Core Business Suite \(CBS\), it follows two steps installation process. The CBS app is installed first, followed by its corresponding apps mentioned under the Not installed tab. The green banner shows up only for CBS setup process.

6.  Review the information in the Configuration insights section.

    Once an app is installed, corresponding information about the new configurations that have either been added or updated show up in the Configuration insights section.

    **Note:** This section is visible only for CBS setup process. This section shows up only when you have an application under the Installed tab for the CBS setup process.

    Select **More info** to show the total steps configured for each module.

    **Note:** The **More info** count reflects the combined total of manual and default configurations applied.

7.  Select **Upload batch** to upload a batch file and set up the update set for Setup Agent.

    **Note:** This step is applicable only if you need to setup the update set for either ITSM or CBS. See [Manage update set for Setup Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ia-update-set.md) for more information.

8.  Expand What's included to view the applications included in the app bundle.

    You can also explore the Helpful resources section in Product Hub page that include links to configuration guidance, product documentation, release notes, and the ServiceNow Community.

    **Note:** The What's included section stays collapsed by default.

9.  Select **Configure** to move to the Configuration Console page.

    See [Configure in Setup Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ia-config-landing.md) for more information.


**Parent Topic:**[Administer Setup Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ia-administer.md)

