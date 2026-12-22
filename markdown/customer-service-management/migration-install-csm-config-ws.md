---
title: Install CSM/FSM Configurable Workspace
description: Before you migrate, install the Customer Service plugin \(com.sn\_customerservice\) on your instance. Installing this plugin gives you access to CSM Configurable Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/customer-service-management/migration-install-csm-config-ws.html
release: australia
topic_type: task
last_updated: "2026-11-13"
reading_time_minutes: 2
breadcrumb: [Migrate from Agent Workspace to CSM/FSM Configurable Workspace, CSM Configurable Workspace, Organize agent workspaces, Configure, Customer Service Management]
---

# Install CSM/FSM Configurable Workspace

Before you migrate, install the Customer Service plugin \(com.sn\_customerservice\) on your instance. Installing this plugin gives you access to CSM Configurable Workspace.

## Before you begin

Role required: admin

-   Confirm that valid CSM licenses and user roles are in place.
-   Set up your foundational data and access management. For more information, see [Set up your environment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/set-up-your-environment.md).
-   Enable your communication channels. For more information, see [Configure omnichannel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/enable-comm-channels.md).
-   If cases should be assigned to agents or groups automatically, set up routing and work assignment. For more information, see [AWA for CSM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/awa-csm-overview.md).
-   If domain separation and delegated admin are enabled, make sure that the administrative user is in the global domain during installation. Otherwise, the following error appears: `Application installation is unavailable because another operation is running: Plugin Activation for <plugin name>`.
-   Recommended: Familiarize yourself with ServiceNow administration fundamentals, CSM case types, CSM workspace configuration, and [UI Builder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ui-builder-overview.md).

## About this task

Both workspaces can coexist on the same instance, so you can pilot the new workspace with a smaller agent group before switching everyone over.

**Procedure**

## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

2.  Search for `com.sn_customerservice`.

    You can search for the plugin by its name or ID. If you can't find the plugin, you might have to request it from ServiceNow.

3.  Select **Install**.

    Installing the plugin also installs the CSM Configurable Workspace components. For information about the components installed with a plugin, see [Find components installed with an application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/find-components.md).

    **Note:** Additional plugins are required for phone integration. If you integrate CSM Configurable Workspace with other ServiceNow applications, such as ITSM, ITOM, or Customer Project Management, additional configuration is required.

    A message appears when the installation is complete.

4.  Open **CSM/FSM Configurable Workspace** from the **Workspaces** menu, or navigate to **All** &gt; **Workspace Experience** &gt; **Workspaces** &gt; **CSM Configurable Workspace Home**.

    You can also navigate directly to `https://<instance>/now/cwf/agent`.


## What to do next

If you're setting up CSM Configurable Workspace for the first time, consider the guided setup. For more information, see [Set up CSM Configurable Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/csm-config-workspace-set-up.md).

