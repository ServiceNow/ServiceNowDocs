---
title: Activate External User Self-Registration
description: You can activate the External User Self-Registration plugin \(com.snc.external\_user\_self\_registration\) if you have the admin role.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/platform-security/authentication/external-user-registration-plugin.html
release: australia
product: Authentication
classification: authentication
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Self-register to ServiceNow instance, Authentication, Access Management]
---

# Activate External User Self-Registration

You can activate the External User Self-Registration plugin \(com.snc.external\_user\_self\_registration\) if you have the admin role.

## Before you begin

Role required: admin

## About this task

## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

2.  Find the plugin using the filter criteria and search bar.

    You can search for the plugin by its name or ID. If you cannot find a plugin, you might have to request it from ServiceNow personnel.

3.  Select **Install** to start the installation process.

    **Note:** When domain separation and delegated admin are enabled in an instance, the administrative user must be in the **global** domain. Otherwise, the following error appears: `Application installation is unavailable because another operation is running: Plugin Activation for <plugin name>.`

    You will see a message after installation is completed. For information about the components installed with a plugin, see [Find components installed with an application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/find-components.md).


## Result

The plugin creates these records and components:

-   Transformation maps that map registered users from the activation table to the user and self-registered user tables. The map names include a number, for example `u_reg_xmap_[number]`.
-   Registration, activation, and user tables. The table names include a number, for example `u_user_reg_req_[number]`.
-   A record producer and its variables for the registration form.
-   Widgets for the registration form.

The REST operation that submits the registration form doesn't require authentication, so external users can submit the form without signing in.

