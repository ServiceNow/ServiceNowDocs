---
title: Migrate existing change creator
description: Migrate an existing setup if you set up the change creator earlier and its credential is stored in Discovery credentials.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/cloud-cost-management/migrate-existing-change-creator.html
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

# Migrate existing change creator

Migrate an existing setup if you set up the change creator earlier and its credential is stored in Discovery credentials.

## Before you begin

Role required: admin

## Procedure

1.  In Discovery Credentials, open the active credential that has the `clin_change_creator` alias and note the user name.

    By default, it's `clin.change.creator`. The password can't be read back. If you don't know it, reset the user's password and use the new password in the following steps.

2.  Confirm that the user is active and has the `sn_change_write`, `rest_service`, and `catalog` roles.

3.  Create a Basic Auth Profile named `clin_change_creator` with the same user name and password as the existing change creator.

4.  Save the record and copy its sys\_id.

5.  Create or update the property `sn_clin_core.change_creator.basic_auth_profile` with the sys\_id of the profile.

6.  Verify the setup by following the steps in the verification section.

7.  After a successful test, deactivate the credential that has the `clin_change_creator` alias.

    Keep the credential deactivated rather than deleting it until you're sure it isn't needed.


## What to do next

Verify the setup:

1.  In `sys_properties.list`, confirm that `sn_clin_core.change_creator.basic_auth_profile` contains the sys\_id of the `clin_change_creator` profile.
2.  Log in as an insights owner who doesn't have the change creator role.
3.  Schedule a Reserved Savings or unused resource job.
4.  Confirm that a change request is created and that **Opened by** and **Requested by** show the insights owner, not `clin.change.creator`.

