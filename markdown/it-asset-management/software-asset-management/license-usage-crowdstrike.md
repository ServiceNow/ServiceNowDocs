---
title: License usage breakdown for CrowdStrike products
description: View the license usage breakdown for CrowdStrike products to understand how your license rights are used and the methodology behind license calculations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/software-asset-management/license-usage-crowdstrike.html
release: brazil
product: Software Asset Management
classification: software-asset-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Software Asset Management references, Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# License usage breakdown for CrowdStrike products

View the license usage breakdown for CrowdStrike products to understand how your license rights are used and the methodology behind license calculations.

View the license usage breakdown for your CrowdStrike products by navigating to the **Software Asset Workspace** &gt; **License usage** &gt; **Publishers**. Select the publisher card for CrowdStrike to view the license usage on the Publisher details page.

<table id="table_aqj_ktx_13c"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Sensor usage

</td><td>

The type of workload on which the CrowdStrike sensor is deployed.

</td></tr><tr><td>

Count

</td><td>

The number of licenses available for a workload.

</td></tr><tr><td>

License metric

</td><td>

License metric for CrowdStrike that identifies how licenses are measured, billed, and consumed for the workload.-   **Reserved Hourly Average Sensor**: This metric counts the number of unique active endpoints per clock-hour and averages them over a rolling 28-day period. The count of **Reserved Hourly Average Sensor Licenses** resets at the start of each clock-hour.
-   **Sensor Subscription**: This metric calculates license usage by averaging endpoint counts over four consecutive weeks. Weekly endpoint counts are based on the total number of endpoints consumed in the previous seven days.

</td></tr></tbody>
</table>**Parent Topic:**[Software Asset Management references](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/references.md)

**Related topics**  


[View calculations for your licenses in workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/licenses-required-workspace.md)

