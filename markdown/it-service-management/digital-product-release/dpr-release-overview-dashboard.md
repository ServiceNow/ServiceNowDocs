---
title: Release Overview dashboard
description: The Release overview dashboard displays key metrics and status information for a product release, enabling product teams to assess readiness.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/digital-product-release/dpr-release-overview-dashboard.html
release: brazil
product: Digital Product Release
classification: digital-product-release
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Release dashboards, Explore, Digital Product Release, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Release Overview dashboard

The Release overview dashboard displays key metrics and status information for a product release, enabling product teams to assess readiness.

\[Omitted image "dpr-release-dashboard.png"\] Alt text: Release Overview dashboard provides high-level information about a release and its progress.

## Required ServiceNow AI Platform roles

sn\_dpr\_model.product\_manager, sn\_dpr\_model.release\_admin, sn\_dpr\_model.release\_coordinator, or sn\_dpr\_model.release\_user, needed to see the dashboard.

## Access the Release Overview dashboard

To open the dashboard, navigate to **Workspaces** &gt; **Digital Product Release Workspace**. Select the releases icon \(\[Omitted image "dpr-icon-release.png"\] Alt text: Releases icon.\) and then select a release from the Releases list.

## Widgets

<table id="table_n4k_xm2_c1c"><thead><tr><th>

Widget

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Release start date

</td><td>

Start date of the release.If the release isn’t started, the planned start date is shown. After the release starts, the actual start date is shown.

</td></tr><tr><td>

Release end date

</td><td>

End date of the release.If the release isn’t closed, the planned end date is shown. After the release is closed, the actual end date is shown.

</td></tr><tr><td>

Release target date

</td><td>

Readiness target date of the release.

</td></tr><tr><td>

Risk score

</td><td>

Risk level of a release. This score is calculated based on the overdue tasks and policy failures.For more information, see [Risk score for a release](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/digital-product-release/dpr-risk-score-release.md).

</td></tr><tr><td>

Release tasks

</td><td>

Number of tasks in the release, grouped by their state.

</td></tr><tr><td>

Change requests

</td><td>

Total number of change requests in different phases of the release, grouped by their state.

</td></tr><tr><td>

Policies

</td><td>

Number of policies, grouped by their state.

</td></tr><tr><td>

Approvals

</td><td>

Number of approval tasks, grouped by their state.

</td></tr><tr><td>

Enhancements

</td><td>

Product enhancements in the release, grouped by their state.

</td></tr><tr><td>

Work items

</td><td>

Work items in the release, grouped by their type, and stacked by their state.

</td></tr><tr><td>

Related tasks

</td><td>

Related tasks linked to the release, grouped by their type, and stacked by their state.

</td></tr></tbody>
</table>**Note:** Counts and charts reflect only tasks, policies, approvals, and other items mapped to active phases. Items associated with a cancelled or superseded phase \(for example, after a phase restart\) aren't included.

**Parent Topic:**[Digital Product Release dashboards](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/digital-product-release/dpr-dashboard-release.md)

**Related topics**  


[Release Quality dashboard]()

[Release dashboard for a multi-product release]()

[Release Overview dashboard for a multi-product release]()

