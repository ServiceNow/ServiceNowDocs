---
title: Microsoft 365 license optimization
description: Find Software Asset Management optimization recommendations for Microsoft 365 based on usage.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/software-asset-management/m365-lic-opt.html
release: brazil
product: Software Asset Management
classification: software-asset-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Microsoft 365 SaaS License Management success guide, Success Guides, Success portal view in Software Asset Workspace, Software Asset Workspace, Exploring Software Asset Management, Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Microsoft 365 license optimization

Find Software Asset Management optimization recommendations for Microsoft 365 based on usage.

<table id="table_vzd_qhc_2xb"><thead><tr><th>

Report

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Microsoft 365 subscription details

</td><td>

Number of active, inactive, and unassigned user subscription details for Microsoft 365, Office 365, and Power BI products, which are grouped by software models.

 Select a data point to view more details about the user subscriptions for a software model.

-   Select the **Active subscriptions** bar to view the active user subscriptions, where the last activity date is equal to or less than 90 days.
-   Select the **Inactive subscriptions** bar to view the inactive subscriptions, where the last activity date is empty or was before 90 days.
-   Select the **Unassigned subscriptions** bar to view the number of available rights or user subscriptions that are unassigned.

</td></tr></tbody>
</table><table id="table_xwp_j3c_2xb"><thead><tr><th>

Report

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Microsoft 365 optimization recommendations

</td><td>

Number of licenses per month that can be downgraded or reclaimed based on recommended downgrade, double licensed, and consolidate candidates. This report displays data for the last 12 months.

Select any bar to view more details and act on the recommended downgrade or dual license candidates for a given month.-   Select a bar that is marked as **Downgrades from Office 365 E5 to E3** to view the list of candidates that can be downgraded from Office 365 E5 to Office 365 E3. Select a candidate from the list to downgrade the related license.
-   Select a bar that is marked as **Downgrades from Office 365 E3 to E1** to view the list of candidates that can be downgraded from Office 365 E3 to Office 365 E1. Select a candidate from the list to downgrade the associated license.
-   Select a bar that is marked as**Downgrades from Microsoft 365 E5 to E3** to view the list of candidates that can be downgraded from Microsoft 365 E5 to Microsoft 365 E3.
-   Select a bar that is marked as **Downgrades from Microsoft 365 E3 to F3** to view the list of candidates that can be downgraded from Microsoft 365 E3 to Microsoft 365 F3.
-   Select a bar that is marked as **Consolidate** to view the list of consolidated Microsoft 365 optimization candidates.

</td></tr></tbody>
</table><table id="table_opr_dkc_2xb"><thead><tr><th>

Report

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Potential savings by optimizing licenses

</td><td>

Potential cost savings for licenses on your physical hosts and clusters that are based on recommended license optimizations.**Note:** This report is available only for Microsoft Windows Server licenses.

Select the report to view details about the recommended license optimizations and associated cost savings for each host or cluster. License optimizations include the recommended license, recommended rights, and recommended spending.For more information on license optimization, see [License optimization for Microsoft subscriptions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/o365-usage-activity.md).

</td></tr><tr><td>

Microsoft 365 potential savings by type

</td><td>

Potential monthly savings for Microsoft 365 and Office 365 licenses that are based on recommended downgrade, double license, and consolidate candidates. This report displays potential savings for the last 12 months.

Select any bar to view more details about the recommended downgrade or dual license candidates for a given month.-   Select a bar that is marked as **Downgrades** to view the list of candidates that can be downgraded to a previous version of Microsoft 365 and Office 365.
-   Select a bar that is marked as **Double Licensed Users** to view the list of candidates with both Microsoft 365 and its applications \(Office 365, Enterprise Mobility+Security \(EMS\), Windows\) subscriptions.
-   Select a bar that is marked as **Consolidate** to view the list of Microsoft 365 consolidate subscriptions reclamation candidates.

</td></tr><tr><td>

Microsoft 365 portal available subscription details

</td><td>

Number of licenses that are available on the Microsoft portal per subscription.Select a bar to view details about the purchased subscription details, such as software model, product, purchased rights, assigned rights, available rights, and subscription profile.

</td></tr></tbody>
</table>