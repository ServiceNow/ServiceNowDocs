---
title: Operational Technology Risk Management dashboard
description: The Operational Technology \(OT\) Risk Management dashboard contains the risk score and the vulnerability items \(VITs\) of the OT devices at each level of the equipment model.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/operational-technology/industrial-workspace/otvr-risk-management-dashboard.html
release: brazil
product: Industrial Workspace
classification: industrial-workspace
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Dashboard Library in the Industrial Workspace, Explore, Industrial Workspace, Operational Technology]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Operational Technology Risk Management dashboard

The Operational Technology \(OT\) Risk Management dashboard contains the risk score and the vulnerability items \(VITs\) of the OT devices at each level of the equipment model.

## About OT Risk Management dashboard

The OT Risk Management dashboard is available in the Dashboard Library \(\[Omitted image "dashboards-icon.png"\]\) of the Industrial Workspace. The following tables are available for your rolled up vulnerability risk scores in the OT Risk Management dashboard:

-   Vulnerability risk table for your equipment model entities
-   Vulnerability risk table for OT devices with no site assigned

|Table|Description|
|-----|-----------|
|Vulnerability risk table for your equipment model entities|Displays the risk scores for your site's equipment model entities and their VITs. It also highlights the area that poses the most risk and the number of VITs.|
|Vulnerability risk table for no site assigned OT devices|Displays the risk scores and count of vulnerable items for OT devices that aren’t assigned to any site|

You can view all the VIT records created for an entity by selecting the displayed number of VITs. Additionally, you can select a VIT record and view its details.

## Required roles to view the dashboard

To access the OT Risk Management dashboard, you must have the **sn\_otvr.remediation\_owner**, **cmdb\_ot\_isa\_viewer**, and the **admin** role.

## View OT Vulnerability Risk of a site

You can use the Site list to search for and select the site that you want to view on the dashboard.

Select the **OT Vulnerability Risk** from the Select Risk Type list to view the rolled up risk score and the VITs for the selected sites.

**Parent Topic:**[Dashboard Library in the Industrial Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/industrial-workspace/dashboard-library-industrial-workspace.md)

