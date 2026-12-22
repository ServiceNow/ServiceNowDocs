---
title: Configure a change creator user
description: Configure a change creator and a Basic Auth profile so that Cloud Cost Management can create change requests on behalf of insights owners.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/cloud-cost-management/setup-change-creator.html
release: brazil
product: Cloud Cost Management
classification: cloud-cost-management
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 1
breadcrumb: [Create or migrate a change creator role for Cloud Cost Management, Configure, Cloud Cost Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure a change creator user

Configure a change creator and a Basic Auth profile so that Cloud Cost Management can create change requests on behalf of insights owners.

## Before you begin

Role required: admin

## Procedure

1.  Create a ServiceNow user for the change creator role by navigating to **User Administration** &gt; **Users**.

2.  Select **New**.

3.  On the User form, enter the user name `clin.change.creator` and a password.

    \[Omitted image "create-internal-user-ccm.png"\] Alt text: User form to create an internal user in ServiceNow

4.  Enter the other required details, such as first name, last name, and email.

5.  Select the **Internal Integration User** and **Web service access only** options.

    If you don't see the **Web service access only** option on the form, personalize the form and add it from the list view.

6.  Select **Submit**.

    The user record is created.

7.  Open the user record, select the **Roles** tab, and assign these roles to the change creator:

    -   `sn_change_write`
    -   `rest_service`
    -   `catalog`
8.  Create a Basic Auth Profile by opening `sys_auth_profile_basic.list` in the navigator and selecting **New**.

9.  Enter the name `clin_change_creator`, the user name `clin.change.creator`, and the same password that you set for the user.

10. Select **Submit**.

11. Set the system property by opening `sys_properties.list` and creating the property `sn_clin_core.change_creator.basic_auth_profile`.

    If the property already exists, update its value to the sys\_id of the profile.

12. Set the type to **string** and set the value to the sys\_id of the profile.


