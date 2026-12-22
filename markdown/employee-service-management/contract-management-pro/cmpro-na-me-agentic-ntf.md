---
title: Enable notifications for AI extracted metadata and obligations
description: Enable the email notifications for metadata extraction and obligation extraction to notify users when metadata extraction and obligation extraction are complete.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/contract-management-pro/cmpro-na-me-agentic-ntf.html
release: australia
product: Contract Management Pro
classification: contract-management-pro
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure agentic workflows, Configure AI capabilities, Configure, Contract Management Pro, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Enable notifications for AI extracted metadata and obligations

Enable the email notifications for metadata extraction and obligation extraction to notify users when metadata extraction and obligation extraction are complete.

## Before you begin

Role required: admin

## About this task

The **AgenticAIMetadata extraction - Completed** and **AgenticAIObligationExtractionCompleted** notifications are not active by default.

## Procedure

1.  Navigate to **All** &gt; **System Notification** &gt; **Email** &gt; **Notifications**.

2.  In the Name column, search for `AgenticAI`.

3.  Select the notification.

    -   To activate notifications for metadata extraction, select **AgenticAIMetadata extraction - Completed**.
    -   To activate notifications for obligation extraction, select **AgenticAIObligationExtractionCompleted**.
    \[Omitted image "cmpro-agentic-ai-notf.png"\] Alt text: Notifications for metadata extraction and obligation extraction.

4.  On the Notification form, select the **Active** check box.

5.  Select **Update**.


## What to do next

[Configure the URL for metadata extraction notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-config-ext-wrkspc-email.md)

**Parent Topic:**[Configuring agentic workflows in ServiceNow Otto for Contract Management Pro](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-conf-agentic-workflow.md)

**Related topics**  


[Activate business rules for the Manage contract repository agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/conf-repository-agentic-ai.md)

[Set the default notice period for the Manage contract repository agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/conf-sys-prop-default-np.md)

[Update the contracts AI agents handler script include](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-script-includ-agenticAI.md)

