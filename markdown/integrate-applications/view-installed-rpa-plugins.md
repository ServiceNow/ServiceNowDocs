---
title: View installed RPA Hub plugins
description: View a list of available RPA Hub plugins, the plugin versions, and dependency packs to verify the availability of a specific version that you want to install and use on the RPA Desktop Design Studio.Use the installed RPA plugins form to view a list of available RPA Hub plugins, the plugin versions, and dependency packs to verify the availability of a specific version that you want to install and use on the RPA Desktop Design Studio.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/view-installed-rpa-plugins.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Monitor, RPA Hub, Robotic Process Automation \(RPA\) Hub, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# View installed RPA Hub plugins

View a list of available RPA Hub plugins, the plugin versions, and dependency packs to verify the availability of a specific version that you want to install and use on the RPA Desktop Design Studio.

## Before you begin

Role required: sn\_rpa\_fdn.rpa\_release\_manager, sn\_rpa\_fdn.rpa\_business\_user, sn\_rpa\_fdn.rpa\_support\_user, sn\_rpa\_fdn.rpa\_developer, sn\_rpa\_fdn.rpa\_robot, or sn\_rpa\_fdn.rpa\_admin

## About this task

Plugin is a software component that adds a specific feature for an interaction with third party applications such as Microsoft Office 365, Google Chrome, Windows, and so on.

These Plugins are automatically downloaded from via APIs and then used in the automation. They are downloaded as zip files which contain the required DLLs.

Robotic Process Automation \(RPA\) plugins are beneficial as they reduce the development efforts, error rates, and implementation time. These plugins extend the capability of the RPA product. For example, RPA Chrome Plugin enables the RPA application to automate tasks on the Google Chrome browser. Similarly, RPA Excel plugin enables RPA applications to interact with excel files.

## Procedure

1.  Navigate to **All** &gt; **Robotic Process Automation** &gt; **RPA Hub Workspace**.

2.  Select the list icon \(\[Omitted image "rpahublist-icon.png"\] Alt text: List icon.\).

3.  On the **Lists** tab, under **Administration**, select **Installed RPA Plugins**.

4.  Open an installed RPA Hub plugin to view the details.

5.  On the **Installed RPA Plugin Version** tab, select a version to view the plugin version details.

6.  On the **Installed RPA Plugin - Dependency Pack** tab, select a dependency pack to view the details.


**Parent Topic:**[Monitoring automations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/monitoring-automations-rpa.md)

## Installed RPA plugins form

Use the installed RPA plugins form to view a list of available RPA Hub plugins, the plugin versions, and dependency packs to verify the availability of a specific version that you want to install and use on the RPA Desktop Design Studio.

|Field|Description|
|-----|-----------|
|Name|Name of the installed RPA plugin.|
|Latest Installed Version|Latest version of the installed RPA plugin.|
|Available to Project Type|Type of the installed RPA plugin.|
|Author|Author of the installed RPA plugin.|
|Install Order|Order of the installation of the installed RPA plugin.|
|Load Default|Option if the installed RPA plugin is loaded by default.|
|Obsolete|Option if the installed RPA plugin is supported.|
|Demised|Option if the installed RPA plugin is not available.|
|Visible|Option if the installed RPA plugin is visible.|
|Mandatory|Option if the installed RPA plugin is required.|
|Description|Description of the installed RPA plugin.|

