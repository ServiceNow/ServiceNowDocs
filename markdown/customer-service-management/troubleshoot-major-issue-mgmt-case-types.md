---
title: Troubleshoot major issue management for case types
description: Resolve common problems when you use major issue management with case types.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/customer-service-management/troubleshoot-major-issue-mgmt-case-types.html
release: australia
topic_type: reference
last_updated: "2026-12-11"
reading_time_minutes: 1
breadcrumb: [Configure major issue management, Configure case management, Case management, Organize agent workspaces, Configure, Customer Service Management]
---

# Troubleshoot major issue management for case types

Resolve common problems when you use major issue management with case types.

|Problem|Cause|Solution|
|-------|-----|--------|
|The **Propose as major case** option is missing.|Case type support is off, the case type is excluded, or the user doesn't have a required role.|Check that the `enable_case_type_for_major_case` property is true and that the case type isn't excluded. Check that the user has the sn\_esm\_agent, major\_issue\_manager, or customerservice\_manager role.|
|The **Create Child Cases** action doesn't appear.|The case type has a custom action layout that doesn't include the action.|Add the action to the custom action layout.|
|The **Close case** action appears twice.|The action is defined on both the base case and the case type.|Remove the duplicate action.|
|Case creation fails when you promote a candidate.|A field that the case type requires isn't defined as a required field.|Ask an admin to add the field to the required fields for the case type.|
|Child cases aren't created.|The **Affected Customers** field is missing from the form, or the recipient list type isn't supported.|Add the field to the case type form. Use an account, consumer, or business organization recipient list.|
|Child cases don't close with the major case.|Resolution requirements, such as resolution notes, differ between the case types.|Align the resolution requirements across the case types.|
|Fields don't copy to the major case.|The field isn't defined as a copied field for the case type.|Ask an admin to add the field to the copied fields for the case type.|

