---
title: Organizational plugins for Strategic Portfolio Management
description: Strategic Portfolio Management offerings help you better manage demand, balance resources, manage agile and waterfall projects, perform budget planning, and map costs to technical and business services.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-business-management/it-business-management-bu-level.html
release: australia
topic_type: reference
last_updated: "2026-03-12"
reading_time_minutes: 4
breadcrumb: [Strategic Portfolio Management]
---

# Organizational plugins for Strategic Portfolio Management

Strategic Portfolio Management offerings help you better manage demand, balance resources, manage agile and waterfall projects, perform budget planning, and map costs to technical and business services.

## Plugins at the organization level

-   **Organization Extension \(com.snc.organization\_extension\) plugin**

    Organization Extension \(com.snc.organization\_extension\) plugin activates Goals, Business unit, Enterprise strategy, and Business unit strategy entities. It is available on zBoot to all customers with demo data.

    Business Units, Goals, Enterprise Strategy, and Business Unit Strategy modules are available in the Organization application menu.

    Business Applications and Business Capabilities modules are also available within the Organization application menu. Their related tables are moved to Configuration Management \(CMDB\) \(com.snc.cmdb\) plugin, which is available on zBoot but without demo data.

-   **Business Stakeholder \(com.snc.business\_stakeholder\) plugin**

    Business Stakeholder \(com.snc.business\_stakeholder\) plugin is activated at the SPM business unit level and contains business stakeholder read-only role \(child\) plugins at SPM product levels. Activating the child plugins at the product level enables the read-only access role at the respective product level. Users with this role can view and approve reports at their product level. Following are the child plugins activated at the product levels:


|Plugin|Description|
|------|-----------|
|Read only roles for PPM Standard \(com.snc.pmo\_read\_roles\) plugin|The plugin provides the Read only roles for Project Portfolio Management \(PPM\) and Timecard \(sn\_ppm\_read\). Users with this role can access Portfolio, Program, and Timecard dashboards along with the Resources report. For more information on the list of dashboards and the levels of accessibility on the underlying tables, see [Read only roles for PPM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/ppm-collaboration/business-stakeholder-role-ppm.md).|
|Read only roles for Agile 2.0 \(com.snc.agile\_read\_roles\) plugin|The plugin provides a Read only role for Agile Development 2.0, Scrum Programs, and Performance Analytics Content Pack for Agile 2.0 applications. A user with this role can read and retrieve data from these applications and generate reports and dashboards. For information on plugin availability and data access, see [Business stakeholder role for Agile 2.0](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/agile-development/business-stakeholder-role-agile-dev-2-0.md).|
|Read only roles for SAFe \(com.snc.safe\_read\_roles\) plugin|The plugin provides a Read only role for Essential SAFe, Portfolio SAFe, and Performance Analytics Content Pack for Essential SAFe. A user with this role can read and retrieve data from these applications and generate reports and dashboards. For information on plugin availability and data access, see [Business stakeholder role for SAFe](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/scaled-agile-framework-safe/business-stakeholder-role-for-essential-safe-and-portfolio-safe.md).|
|Read only roles for Test Management 1.0 \(com.snc.tm1\_read\_roles\) plugin|The plugin provides a Read only role for Test Management 1.0. A user with this role can read and retrieve data from these applications and generate reports and dashboards. For information on plugin availability and data access, see [Business stakeholder role for Test Management 1.0](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/test-management/business-stakeholder-role-tm-1.md).|
|Read only roles for Test Management 2.0 \(com.snc.tm2\_read\_roles\) plugin|The plugin provides a Read only role for Test Management 2.0. A user with this role can read and retrieve data from these applications and generate reports and dashboards. For information on plugin availability and data access, see [Business stakeholder role for Test Management 2.0](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/test-management/business-stakeholder-role-test-mgmt2.md).|

<table id="table_jrk_krf_njc"><thead><tr><th>

Application name

</th><th>

Business stakeholder role

</th><th>

Contains roles

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Strategic Planning Workspace-   Product Feedback
-   Next Experience for Demand Management
-   Portfolio Planning
-   Enterprise Agile Planning

</td><td>

Business stakeholder\[business\_stakeholder\]

</td><td>

-   sn\_align\_core.ap\_read\_only
-   sn\_align\_core.eap\_read\_only
-   sn\_align\_ws.spw\_capacity\_read
-   sn\_apw\_advanced.spw\_goal\_user\_read

</td><td>

-   Can create and update portfolio plans and free-form roadmaps.
-   Can add notes, comments, or attachments to portfolio plans and roadmaps that are shared with them.
-   Can personalize the roadmaps.
-   Can view generated resource capacity for planning items in the Capacity Planning screen.
-   Can fill out the assessments for scoring and reviews demands before they are approved.
-   Can view goals defined for the portfolio plan.
-   In Enterprise Agile Planning, view EAP planning items and stories across teams and iterations in the Backlog, planning board, hierarchy tabs, dashboard widgets on the Home tab, and team-level Docs.

 **Note:** Users with this role do not have access to create or edit any roadmap items.

</td></tr><tr><td>

Portfolio Planning Workspace-   Next Experience for Demand Management
-   Portfolio Planning

</td><td>

Business stakeholder\[business\_stakeholder\]

</td><td>

-   sn\_align\_core.ap\_read\_only
-   sn\_align\_ws.spw\_capacity\_read
-   sn\_gf.goal\_user\_read

</td><td>

-   Can create and update portfolio plans and free-form roadmaps.
-   Can add notes, comments, or attachments to portfolio plans and roadmaps that are shared with them.
-   Can fill out the assessments for scoring and reviews demands before they are approved.
-   Can personalize the roadmaps.
-   Can view generated resource capacity for planning items in the Capacity Planning screen.
-   Can view goals and related records using the platform view.

 **Note:** Users with this role do not have access to create or edit any roadmap items.

</td></tr><tr><td>

Project Workspace

</td><td>

sn\_ppm\_read

</td><td>

-   demand\_approver
-   timecard\_approver

</td><td>

-   Can view projects, project tasks, risks, issues, actions, decisions, and status reports.
-   Can approve demands and timecards.
-   Can comment on demands when added as a collaborator.

 **Note:** Users with this role have read-only access and can't create or edit project records.

</td></tr><tr><td>

Resource Management Workspace

</td><td>

sn\_ppm\_read

</td><td>

-   sn\_spm\_ewd.ewd\_read
-   timecard\_approver
-   pa\_viewer
-   sn\_gf.goal\_user\_read
-   planning\_console\_user
-   demand\_approver
-   canvas\_user

</td><td>

Only users with the PPS Resource role are considered for resource planning, and only users or groups with the PPS resource role appear in resource plans.

</td></tr></tbody>
</table>