---
title: Viewing SIR Workspace Dashboards
description: This section presents the important metrics to analyze your Security Incident Response process such as new security incidents or the average age of open security incidents.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/working-with-analysts-dashboard.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Security Incident Response Workspace, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Viewing SIR Workspace Dashboards

This section presents the important metrics to analyze your Security Incident Response process such as new security incidents or the average age of open security incidents.

In the Classic UI, there are few standard dashboards available under homepage and Performance Analytics Dashboards that are available when Performance Analytics for Security Incident Response plugin is installed. All of these will now be available in the new workspace under the **SIR Dashboards** section.

**Standard Dashboards under homepage**:

-   Security Incident Response Overview
    -   Security Analyst Overview
    -   Security Incident Manager Overview
    -   CISO Reporting Overview
    -   Security Incident Response Health
-   **Platform Analytics for Security Incident Response**
    -   Security Incident Explorer
    -   CISO Dashboard \(future release\)
    -   Security Incident Management
    -   Security Incident Management Premium KPIs
    -   Security Operations Efficiency
    -   Context Sensitive Analytics – SI Dashboard

**Note:** There might be some repetition of dashboards across standard and platform analytics for security incident response dashboards such as CISO Dashboard. When the plugin is installed, there will be additional content in these dashboards and will not be available as duplicate.

Users need to install the plugin for the dashboards listed under Platform Analytics for Security Incident Response Dashboards to be present in the workspace. Otherwise, only the standard dashboards will be available.

In the current version of the SIR Workspace, the following dashboards are available under the **SIR Dashboards** section.

|Dashboard|Description|
|---------|-----------|
|Standard Dashboard|
|Security Analyst Overview|Security analysts can view security incidents summarized based on analyst’s critical priority work, high priority work, security Incidents that are assigned to the analyst, tasks assigned to the analysts, and incident count.|
|Security Incident Manager Overview|Provides managers with a high-level overview of the critical or high priority security incidents at a team level, SLAs that are about to expire in 24 hours, and weekly incident trends on the instance.|
|CISO Reporting Overview|This dashboard provides Chief Information Security Officers \(CISOs\) with a high-level reporting overview of security incidents and weekly incident trends on the instance.|
|Security Incident Response Health|This dashboard provides a centralized view of incident response process implementation, issues and errors, and performance metrics.|
|Performance Analytics \(PA\) for Security Incident Response Dashboards|
|Security Incident Explorer|With this dashboard, security managers and analysts can view security incidents summarized and grouped by category, subcategory, location, priority, and business impact. These views let managers and analysts quickly gain insight into the frequency in which attacks are occurring and which business services are affected.|
|Security Incident Management|With this dashboard, security managers can easily track the volume, performance, and progress of security incidents from initial analysis/detection to containment, eradication, and recovery.|
|CISO Dashboard|Proposed to support in future release.|
|Security Operations Efficiency|With this dashboard, managers and analysts can view overall efficiency metrics and measure the performance of the SOC.|
|Security Incident Management Premium KPIs|With this dashboard, security managers can track and view the volume, performance, and progress of security incidents from initial analysis/detection to containment, eradication, and recovery.|
|Context Sensitive Analytics – S|Managers and analysts can view the open security incidents, the average age of open Security Incidents, the average close time of security incidents, the percentage of security incidents that were opened and closed on the same day, and the percentage of the incidents that were not updated in the last 5 days and 30 days.|

## Access SIR and PA Dashboards

The **SIR Dashboards** icon displayed on the left side of the workspace home page.

**Note:** Users with sn\_si.manager or sn\_si.admin access can edit the dashboards. The users must be within the same scope of the dashboards that the user is trying to make edits. For example, security analyst overview dashboard is available in the SIR workspace, then the user should also be in the same SIR workspace scope to make the edits to the dashboard.

1.  Navigate to **Workspaces** &gt; **Security Incident Response Workspace**.
2.  Select **SIR Dashboards** \[Omitted image "dashboard.png"\] Alt text: Dashboard iconicon.
3.  Select the desired Dashboard from the drop down list.

    \[Omitted image "dashboard-drop-down.png"\] Alt text: Selecting the Security Incident Explorer Dashboard.


You can edit the dashboards, add new elements to the dashboards, and create your own dashboards. For more information on how to use dashboards, see [Working with responsive dashboards](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/c_ResponsiveDashboards.md)

