---
title: Configure a case type for major issue management
description: Set up a case type so that agents can propose and promote cases of that type to major cases and create child cases of the same type.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/customer-service-management/configure-case-type-major-issue-mgmt.html
release: australia
topic_type: task
last_updated: "2026-12-11"
reading_time_minutes: 2
breadcrumb: [Configure major issue management, Configure case management, Case management, Organize agent workspaces, Configure, Customer Service Management]
---

# Configure a case type for major issue management

Set up a case type so that agents can propose and promote cases of that type to major cases and create child cases of the same type.

## Before you begin

Role required: admin

Test each case type on a non-production instance before you release the changes to users.

## Procedure

1.  Enter `sys_properties.list` in the navigation filter, open the `enable_case_type_for_major_case` property, and set it to true.

    This property is true by default on new instances. On upgraded instances, it's false so that existing behavior doesn't change, and all major cases are created as base cases until you set it to true.

2.  Exclude any case types that you don't want to use with major issue management.

    For details, see [Exclude a case type from major cases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/exclude-case-type-from-major-cases.md). Order and onboarding cases are excluded by default.

3.  Add the **Affected Customers** field to the form layout of each case type that uses child cases.

    Child cases are created from this field. Without it, the **Create Child Cases** action can't create child cases from the recipient list.

4.  Check the UI actions on each case type form.

    1.  If the case type has a custom action layout, add the **Create Child Cases** action to that layout.

        Case types inherit this action from the base case table until a custom action layout exists.

        Make sure that the **Close case** action appears only once. If it appears from both the base case and the case type, remove the duplicate.

5.  Configure synchronization from major cases to child cases.

    For details, see [Configure case synchronization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/config-major-case-synchronization.md). Fields are copied when a child case is created. Changes synchronize to child cases when you save the major case and select **OK** in the confirmation pop-up.

6.  If the case type uses its own state values, confirm that a major case promoted from a candidate in the New state moves to the Open state.

7.  Test the major case workflow for the case type.

    1.  As a user with the sn\_esm\_agent role, propose a case of this type as a major case candidate.

    2.  As a user with the major\_issue\_manager role, promote the candidate.

        The major case has the same case type as the proposed case, the expected fields have values, and the proposed case appears as a child case.

    3.  Create child cases from the **Affected Customers** list.

        Each child case has the same case type as the major case and is linked to it.

    4.  Reject a candidate.

        The case moves to the Rejected state, and the reason appears in the work notes. The case can be proposed again.

    5.  Close the major case.

        The child cases close with the major case.

    6.  Check that the **Create Child Cases** and **Close case** actions appear on the case type form.


**Related topics**  


[Major issue management for case types](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/major-issue-mgmt-case-types.md)

[Troubleshoot major issue management for case types](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/troubleshoot-major-issue-mgmt-case-types.md)

