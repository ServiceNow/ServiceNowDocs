---
title: Activate Release Management
description: Activate the Release Management plugin \(com.snc.release\_management\_v2\) with the admin role.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/release-management/t\_ActivateReleaseManagement.html
release: brazil
product: Release Management
classification: release-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Release Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Activate Release Management

Activate the Release Management plugin \(com.snc.release\_management\_v2\) with the admin role.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

2.  Find the plugin using the filter criteria and search bar.

    You can search for the plugin by its name or ID. If you cannot find a plugin, you might have to request it from ServiceNow personnel.

3.  Select **Install** to start the installation process.

    **Note:** When domain separation and delegated admin are enabled in an instance, the administrative user must be in the **global** domain. Otherwise, the following error appears: `Application installation is unavailable because another operation is running: Plugin Activation for <plugin name>.`

    You will see a message after installation is completed. For information about the components installed with a plugin, see [Find components installed with an application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/find-components.md).


-   **[Components installed with Release Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/release-management/components-installed-with-release-management-v2.md)**  
Several types of components are installed with activation of the Release Management v2 plugin, including tables and user roles.

**Parent Topic:**[Release Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/release-management/c_ITILReleaseManagement.md)

