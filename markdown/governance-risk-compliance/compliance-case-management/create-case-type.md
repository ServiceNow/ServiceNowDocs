---
title: Create a case type
description: Create a case type in the GRC: Compliance Case Management application to categorize compliance cases by the type of occurrence. A case type defines which parts of your organization, and which policies, controls, and risks, analysts can connect to a case.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/compliance-case-management/create-case-type.html
release: brazil
product: Compliance Case Management
classification: compliance-case-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Configure, Compliance Case Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Create a case type

Create a case type in the GRC: Compliance Case Management application to categorize compliance cases by the type of occurrence. A case type defines which parts of your organization, and which policies, controls, and risks, analysts can connect to a case.

## Before you begin

A state model for the case type exists, with its workflow states and transitions defined. For steps, see [Create a compliance state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/create-state-model.md).

Role required: sn\_comp\_case.compliance\_case\_admin

## About this task

After you define a case type, the compliance analyst and compliance manager can select the case type on the case form. A case type is mapped with a state model that specifies the workflow states and transition conditions for the compliance case.

For example, your organization handles compliance cases for credit card operations and loan operations as separate case types. Credit card cases follow the base states, such as New, In progress and Complete. Loan cases need an additional Legal review before they can move to Complete. To set this up, you must create a Credit card operations case type and a Loan operations case type, with separate state models for each type. Each credit card case and loan case then follows the workflow of its own case type.

## Procedure

1.  Navigate to **All** &gt; **Compliance Case Management** &gt; **Case types**.

2.  Select **New**.

3.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Label|Label to be displayed for the case type. For example, Credit card cases.|
    |Name|Name of the case type. Use only lowercase letters, numbers, and underscores. For example, credit\_card\_cases.|
    |Category|Category of the case type. This field is automatically set to Compliance case \[sn\_comp\_case\_compliance\_case\].|
    |Active|Option that shows whether the case type is active. This option is read-only. To activate the case type, select **Activate** after you save it.|
    |Description|Description of the purpose of the case type. This description is for the administrator to understand the case type.|

4.  Define the workflow states, assessments, templates, and inbound email settings for the case type.

    For a description of the fields on each tab, see [https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/case-type-form.md](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/case-type-form.md).

5.  Open the form context menu and select **Save**.

    The tabs to configure subtypes, area types, view and assignment rules appear on the form. For a description of the fields on each tab, see [https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/case-type-form.md](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/case-type-form.md).

6.  To activate this case type for compliance cases, select **Activate**.

    The **Activate** button appears after you save the case type. The **Active** option is read-only.

7.  To deactivate an active case type, open the case type and select **Deactivate**.


-   **[Case type and request type forms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/case-type-form.md)**  
Use the Case type or Request type form in the Compliance Case Management application to categorize the compliance cases and requests by their type.
-   **[Create view rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/create-view-rule.md)**  
Define the view rules for the workspace and default view in the GRC: Compliance Case Management application. By defining the rules, you can control how the compliance case or request form appears.
-   **[Create an assignment rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/create-assignment-rule.md)**  
Create an assignment rule and apply it to a compliance case type or request type by using the Compliance Case Management application. By using an assignment rule, you can determine the appropriate person or group to handle a compliance case.

**Parent Topic:**[Configuring Compliance Case Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/configure-compliance-case-management.md)

