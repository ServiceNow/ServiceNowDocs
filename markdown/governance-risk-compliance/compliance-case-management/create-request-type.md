---
title: Create a request type
description: Create a request type in the GRC: Compliance Case Management application to categorize and manage the compliance requests. After you create a request type, the compliance analysts and managers can select the required request type on the request form.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/compliance-case-management/create-request-type.html
release: brazil
product: Compliance Case Management
classification: compliance-case-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, Compliance Case Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Create a request type

Create a request type in the GRC: Compliance Case Management application to categorize and manage the compliance requests. After you create a request type, the compliance analysts and managers can select the required request type on the request form.

## Before you begin

A state model for the request type exists, with its workflow states and transitions defined. For steps, see [Create a compliance state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/create-state-model.md).

Role required: sn\_comp\_case.compliance\_case\_admin

## Procedure

1.  Navigate to **All** &gt; **Compliance Case Management** &gt; **Request types**.

2.  Select **New**.

3.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Label|Label to be displayed for the request type.|
    |Name|Name of the request type. For example, Policy update/enquiry.|
    |Category|Category of the request type. This field is automatically set to sn\_comp\_case\_compliance\_request.|
    |Active|Option to select the request type as active or inactive.|
    |Description|Description about this request type. This description is for the administrator to understand the request type.|

4.  Define the workflow states, assessments, templates, and inbound email settings for the request type.

    For a description of the fields on each tab, see [https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/case-type-form.md](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/case-type-form.md).

5.  Open the form context menu and select **Save**.

    The tabs to configure subtypes, area types, view and assignment rules appear on the form. For a description of the fields on each tab, see [https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/case-type-form.md](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/case-type-form.md).

6.  To activate this request type for compliance requests, select **Activate**.

    The **Activate** button appears after you save the request type. The **Active** option is read-only.

7.  To deactivate an active request type, open the request type and select **Deactivate**.


**Parent Topic:**[Configuring Compliance Case Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/compliance-case-management/configure-compliance-case-management.md)

