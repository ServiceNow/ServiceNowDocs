---
title: Partner Relationship Management roles by persona
description: Find the Partner Relationship Management \(PRM\) roles required for your job function and features that support your workflows.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/prm-roles-by-persona-reference.html
release: brazil
topic_type: reference
last_updated: "2026-08-24"
reading_time_minutes: 7
breadcrumb: [Roles and components installed with PRM, Partner Relationship Management, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Partner Relationship Management roles by persona

Find the Partner Relationship Management \(PRM\) roles required for your job function and features that support your workflows.

## External personas

Partner Relationship Management \(PRM\) roles are organized by job function \(persona\). Each persona includes a list of common tasks and the roles required to complete them. To understand the full inheritance hierarchy of all available roles, see [Roles and components installed with Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/roles-and-components-of-partner-relationship-management.md).

The following personas represent channel partner employees accessing the Partner portal.

## Partner Associate

Access: Partner portal \| Audience: Channel Partner Employees.

Use case: Service support only \| Access level: Read-only \| Role type: Support-focused.

You work for a partner organization and are responsible for reporting support cases. You have read-only access to partner information.

-   Submit a case on behalf of yourself
-   View case status and history
-   View partner information \(read-only\)
-   Access Partner portal home and navigation

|Task|Required role|
|----|-------------|
|Report cases for your partner on the portal|`sn_customerservice.service_organization_contributor`|
|View partner information and case status|`sn_prm.partner_data_viewer`|
|Access the Partner Relationship Management module in all UIs|`sn_prm.partner_ui` \(The Partner Associate role does not include this role. Assign it separately.\)|

Contact your enterprise administrator to assign the `sn_prm.external_partner_associate` role.

## Partner Sales Manager

Access: Partner portal \| Audience: Channel Partner Employees.

Use case: Sales only \| Access level: Full organization access \| Role type: Management level.

You manage sales activities and are responsible for deal registrations, quotes, and opportunities for your organization.

-   Create and submit deal registrations
-   Edit and recall deal registrations post-approval
-   Collaborate on deal approval status
-   Create quotes from opportunities
-   Edit and submit quotes for approval
-   View orders and fulfillment status
-   Access analytics for deals, quotes, and orders
-   Submit cases for support

Contact your enterprise administrator to assign the `sn_prm.external_partner_manager` role.

|Task|Required role|
|----|-------------|
|Create deal registrations|`sn_prm_dr.partner_deal_reg_manager`|
|Submit deal registrations|`sn_prm_dr.partner_deal_reg_manager`|
|View deal status|`sn_prm.partner_data_viewer`|
|Create and submit quotes|`sn_bus_org_qm.org_sales_mgr`|
|View opportunities and orders|`sn_prm.partner_data_viewer``sn_bus_org_opptym.org_sales_mgr`, `sn_bus_org_orm.org_sales_mgr`|
|Submit cases|`sn_customerservice.svc_location_manager_contributor`|

## Partner B2B Sales Rep

Access: Partner portal \| Audience: Channel Partner Employees.

Use case: B2B sales \| Access level: Account-scoped access \| Role type: B2B specialist.

You are a B2B sales specialist with access to assigned B2B accounts only.

Scope: Access is limited to assigned B2B accounts only.

-   Create and submit B2B deal registrations
-   AI-assisted deal registration \(natural language, document upload\)
-   Create quotes from B2B opportunities
-   View B2B orders and fulfillment
-   Access B2B-specific pricing and terms
-   View B2B deal and quote analytics

|Task|Required role|
|----|-------------|
|Create B2B deal registrations|`sn_prm_dr.partner_b2b_deal_reg_initiator`|
|Create B2B quotes|`sn_bus_org_qm.org_b2b_sales_rep`|
|View B2B opportunities|`sn_prm.partner_data_viewer` + `sn_prm_sales.partner_b2b_sales_rep`|

## Partner B2C Sales Rep

Access: Partner portal \| Audience: Channel Partner Employees.

Use case: B2C sales \| Access level: Account-scoped access \| Role type: B2C/Consumer specialist.

You are a B2C/consumer sales specialist with access to assigned B2C accounts only.

Scope: Access is limited to assigned B2C accounts only.

-   Create and submit B2C deal registrations
-   AI-assisted deal registration \(natural language, document upload\)
-   Create quotes from B2C opportunities
-   View B2C orders and fulfillment
-   Access B2C-specific pricing
-   View B2C analytics

|Task|Required role|
|----|-------------|
|Create B2C deal registrations|`sn_prm_dr.partner_b2c_deal_reg_initiator`|
|Create B2C quotes|`sn_bus_org_qm.org_b2c_sales_rep`|
|View B2C opportunities|`sn_prm.partner_data_viewer` + `sn_prm_sales.partner_b2c_sales_rep`|

## Partner Deal Registration Manager

Access: Partner portal \| Audience: Channel Partner Employees.

Use case: Deal registration specialist \| Access level: Organization-wide access \| Role type: Operations focused.

You handle deal registrations and cases for your entire partner organization, including bulk uploads and conflict resolution.

-   Create and submit deal registrations \(all submission modes\)
-   Bulk deal registration via Excel import
-   AI-assisted field mapping for bulk uploads
-   Edit and recall deal registrations
-   Collaborate on deal approval status
-   Handle deal rejection appeals
-   View deal registration metrics and compliance
-   Submit organization-level cases

|Task|Required role|
|----|-------------|
|Create deal registrations|`sn_prm_dr.partner_deal_reg_manager`|
|View deal metrics|`sn_prm.partner_data_viewer`|
|Submit organization cases|`sn_customerservice.svc_location_manager_contributor` \(The Partner Deal Registration Manager role does not include this role. Assign it separately.\)|

## External Partner Manager

Access: Partner portal and CRM Workspace \| Audience: Channel Partner Employees.

Use case: Senior management \| Access level: Organization-wide + workspace access \| Role type: Strategic focus.

You manage the entire partner relationship with both sales and service capabilities, plus strategic analytics.

-   Full deal registration lifecycle \(creation → approval → fulfillment\)
-   AI-assisted deal registration \(all modes\)
-   Quote management and creation
-   Order tracking and viewing
-   Case submission and tracking \(self + customer\)
-   Partner member registration
-   Strategic analytics and performance dashboards
-   Segment and program information access
-   Commission and incentive tracking

Contact your enterprise administrator to assign the `sn_prm.external_partner_manager` role.

|Task|Required role|
|----|-------------|
|Create deal registrations|`sn_prm_dr.partner_deal_reg_manager`|
|Create and submit quotes|`sn_bus_org_qm.org_sales_mgr`|
|View opportunities and orders|`sn_prm.partner_data_viewer`|
|Submit cases|`sn_customerservice.svc_location_manager_contributor`|
|Access analytics|`sn_prm.partner_data_viewer`|
|Manage members|`sn_prm.org_member_manager`|
|Access workspace|`sn_prm.strategic_workspace`|

## Internal personas

The following personas represent enterprise employees accessing the CRM Workspace.

## Enterprise Partner Administrator

Access: CRM Workspace \| Audience: Enterprise Employees.

Role type: Configuration and administration \| Access level: Full system access.

You administer partner relationships and have full access to create, edit, and manage all partner data, programs, and configurations.

|Task|Required role|
|----|-------------|
|Create and edit channel partners|`sn_prm.channel_partner_writer`|
|Create and edit programs|`sn_prm.partner_program_writer`|
|Manage program segments|`sn_prm.program_segment_writer`|
|Configure system properties|`sn_prm.enterprise_partner_admin`|
|Manage segment access|`sn_seg.segment_mgmt_admin`|

## Internal Deal Approver

Access: CRM Workspace \| Audience: Enterprise Employees.

Role type: Deal review and approval \| Responsibilities: Conflict resolution, Commission eligibility.

You review and approve partner deal registrations, identify conflicts, and determine commission eligibility.

-   AI-assisted deal conflict detection
-   AI recommendations for approval/rejection
-   AI summaries of deal information from documents

|Task|Required role|
|----|-------------|
|Review and approve deals|`sn_prm_dr.deal_reg_approver`|
|Track commission eligibility|`sn_prm_dr.deal_commission_viewer`|

## Internal Deal Manager

Access: CRM Workspace \| Audience: Enterprise Employees.

Role type: Deal operations oversight \| Responsibilities: Approver management, SLA tracking.

You oversee the entire deal workflow, manage approvers, and track deal operations metrics.

|Task|Required role|
|----|-------------|
|Manage deal approvers|`sn_prm_dr.deal_reg_admin`|
|Escalate deal conflicts|`sn_prm_dr.deal_reg_admin`|
|View approval metrics|`sn_prm.partner_data_viewer`|

## Internal Account Manager

Access: CRM Workspace \| Audience: Enterprise Employees.

Role type: Partner performance tracking \| Responsibilities: Segment advancement, Strategic planning.

You manage partner relationships, track performance, and identify segment advancement opportunities.

-   AI-powered segment advancement recommendations
-   AI insights on partner performance trends
-   AI-assisted quarterly business review \(QBR\) preparation

|Task|Required role|
|----|-------------|
|View partner metrics|`sn_prm.enterprise_partner_rel_manager`|
|Track deals and conversion|`sn_prm.partner_data_viewer`|
|View segment information|`sn_prm.partner_data_viewer`|

## Role capabilities matrix

Use this table for a quick at-a-glance view of capabilities across all personas.

|Capability|Associate|Sales Manager|B2B and B2C reps|Deal Reg Mgr|Ext Partner Mgr|Admin|
|----------|---------|-------------|----------------|------------|---------------|-----|
|Submit cases|✓|✓|✓|✓|✓|✓|
|Create deals|—|✓|✓|✓|✓|✓|
|Submit quotes|—|✓|✓|—|✓|✓|
|Create/edit programs|—|—|—|—|—|✓|
|View analytics|—|✓|✓|✓|✓|✓|
|Track commissions|—|—|—|—|✓|✓|

**Parent Topic:**[Roles and components installed with Partner Relationship Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/roles-and-components-of-partner-relationship-management.md)

