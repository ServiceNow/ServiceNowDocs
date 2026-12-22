---
title: Configuring Audit Management
description: You can run the GRC Audit Management application by downloading it from the ServiceNow Store and then configuring the settings in the setup checklist to meet your needs. Mandatory and optional setup steps, as well as an implementation checklist, are provided to simplify the setup.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/audit-management/audit-imple-overview.html
release: brazil
product: Audit Management
classification: audit-management
topic_type: concept
last_updated: "2026-11-21"
reading_time_minutes: 1
breadcrumb: [Audit Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Configuring Audit Management

You can run the GRC Audit Management application by downloading it from the ServiceNow Store and then configuring the settings in the setup checklist to meet your needs. Mandatory and optional setup steps, as well as an implementation checklist, are provided to simplify the setup.

The flow of mandatory steps in the checklist is as follows:

\[Omitted image "grc-audit-imple-workflow.png"\] Alt text: Mandatory steps to implement audit management

## Download Audit Management

Before you run GRC: Audit Management \(com.sn\_audit\) in your instance, you must download it from the ServiceNow Store.

## Roles for Audit Management

Assign these roles to give users access to Audit Management. A role that contains other roles also has their access.

|Role|Description|Roles included|
|----|-----------|--------------|
|`sn_audit.admin`|Audit administrator. Deletes engagements, tasks, procedures, tests, test plans, and test templates, and updates engagements.|`sn_audit.manager`|
|`sn_audit.manager`|Audit manager. Creates and updates engagements, creates tasks and activities, and manages the links between engagements and controls, risks, profiles, and test plans.|`sn_audit.user`|
|`sn_audit.user`|Audit user. Creates and updates procedures, tests, test plans, and test templates. Updates engagements, tasks, and activities.|None|
|`sn_audit.reader`|Audit reader. Views audit records, such as engagements, tasks, activities, tests, test plans, and report templates.|None|
|`sn_audit.approver`|Audit approver. Includes the access of the audit reader.|`sn_audit.reader`|
|`sn_audit.external_auditor`|External auditor. Views engagements and tests, and updates tasks and activities.|None|
|`sn_audit.developer`|Creates, updates, and deletes audit report templates. Includes the access of the audit administrator.|`sn_audit.admin`|
|`sn_audit_advanced.engagement_project_manager`|Engagement project manager. The `it_project_manager` and `resource_manager` roles apply when the financial planning plugin is present.|`sn_audit.manager`, `it_project_manager`, `resource_manager`|
|`sn_audit_ws.auditor`|Auditor|`sn_audit.user`|
|`sn_audit_ws.supervisor`|Audit supervisor|`sn_audit_ws.auditor`, `sn_audit.manager`|
|`sn_audit_ws.third_line_manager`|Third line manager for audit entries|None|

## Setup checklist for the GRC Audit Management application

The checklist includes the setup tasks that you are required to complete in your ServiceNow AI Platform® instance. When you have completed these tasks, the base system is ready for operation. Optional setup procedures are also included to enhance Audit Management functionality.

