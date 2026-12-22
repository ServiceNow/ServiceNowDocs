---
title: Edit a parameter in the base system
description: Update the weight of a parameter and enable or disable it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/now-assist-for-csm/edit-a-parameter-in-base-system.html
release: brazil
product: Now Assist for CSM
classification: now-assist-for-csm
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Add a parameter to the skill, Activate the automated quality assurance skill, Use Automated Quality Assurance for CSM, ServiceNow Otto for CSM, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Edit a parameter in the base system

Update the weight of a parameter and enable or disable it.

## Before you begin

Role required: admin

## About this task

Use the parameter editor to modify the weight of a selected parameter. You can activate or deactivate the parameter, but all other details are read-only. The weights of all active parameters must total 100%. The system checks the total before it saves your changes.

## Procedure

1.  In the **Define scoring parameter** step, select a parameter to edit.

    Select the pencil icon next to the parameter to open an edit panel, in which you can update the weight of the parameter.

2.  Select the **Weight** field and enter a new numeric value.

    -   Adjusting Parameter Weights

        1.  Select the weight field for any active parameter to edit it.
        2.  Enter the new weight value as a percentage.
        3.  Adjust weights for other parameters as needed to verify that the total equals 100%.

            **Note:** The system validates that active parameter weights sum to exactly 100% before permitting you to save changes.

    -   Enabling or Disabling Parameters

        1.  Locate the **Active** toggle or check box for the parameter you want to enable or disable.
        2.  Toggle the parameter status: Enable the toggle to activate the parameter in quality scoring and disable the toggle to exclude the parameter from quality scoring. When you disable a parameter, the system prompts you to redistribute its weight among remaining active parameters. Adjust the weights of other parameters to verify that the total equals 100%. Weight redistribution is required because all active parameter weights must sum to 100% for accurate scoring.
3.  Select or clear the **Active** check box.

    Enabled parameters are included in scoring. Inactive parameters are ignored.

4.  Review the remaining fields.

    All other fields are read-only and can't be modified.

5.  Select **Save and Continue**.

    You see an alert confirming that the parameter has been saved and updated.


## Result

The parameter is updated with the new weight and activation status.

**Related topics**  


[Add custom parameter to an existing custom category](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/now-assist-for-csm/add-new-custom-parameter-to-an-existing-custom-category.md)

[Add custom parameter to a category](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/now-assist-for-csm/add-new-custom-parameter-to-a-new-category.md)

