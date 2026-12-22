---
title: Contract Workspace
description: As a contract fulfiller, you can work with the actionable widgets on Contract Workspace to categorize, prioritize, and efficiently work on contract requests.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/contract-management-pro/cncore-contract-workspace.html
release: australia
product: Contract Management Pro
classification: contract-management-pro
topic_type: concept
last_updated: "2026-10-06"
reading_time_minutes: 2
keywords: [Contracts workspace, Fulfiller workspace, Work on contract request, Contract requests, Contract filters, Contracts dashboard, Analytics Center, Contract report viewer, Request type filter]
audience: sn\_cm\_core.contract\_fulfiller
breadcrumb: [Use, Contract Management Pro, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Contract Workspace

As a contract fulfiller, you can work with the actionable widgets on Contract Workspace to categorize, prioritize, and efficiently work on contract requests.

The Contract Workspace homepage provides information on open contract requests, document revisions pending approval, and contracts due to expire. Selecting a widget to displays the related list of contract requests on a separate page. For Donut widgets, you can use the **Group by** filter to view the contract requests by state, status, or type of paper.

\[Omitted image "cmpro-contract-workspace-main.png"\] Alt text: Contract workspace to view open contract requests, document revisions pending approval, and contracts due to expire

<table id="table_xjs_r3d_dbc"><thead><tr><th>

Name

</th><th>

Type

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Unassigned

</td><td>

Score\[Omitted image "icon-single-score-report-p.png"\] Alt text: Score icon.

</td><td>

Number of contract requests that are unassigned.

</td></tr><tr><td>

Assigned to me

</td><td>

Donut\[Omitted image "icon-donut-report-p.png"\] Alt text: Donut icon.

</td><td>

Number of contract requests assigned to you.

</td></tr><tr><td>

My Collaborations

</td><td>

Donut\[Omitted image "icon-donut-report-p.png"\] Alt text: Donut icon.

</td><td>

Number of contract requests to which you have been added as a collaborator.

</td></tr><tr><td>

Pending approvals

</td><td>

Score\[Omitted image "icon-single-score-report-p.png"\] Alt text: Score icon.

</td><td>

Number of contract requests assigned to you for approving a contract document revision that are pending.

</td></tr><tr><td>

Contracts due for expiry

</td><td>

Bar\[Omitted image "column-icon.png"\] Alt text: Bar icon.

</td><td>

Number of expiring contracts that you have executed. The contracts are grouped by the number of days before the contract expires.

</td></tr></tbody>
</table>The Contract Workspace is built through the configurable UI Builder application. For more information, see [UI Builder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/ui-builder-overview.md).

Access to the Contract Workspace requires activation of the Contract Workspace plugin. For more information, see [Activate Contract Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-activate-contract-workspace-plugin.md).

## Contracts dashboard

Users with the contract report viewer \[sn\_cm\_core.contract\_report\_viewer\] role can access the Contracts Dashboard directly from Contract Workspace. The Analytics Center icon appears in the left navigation bar of the workspace only when the user has this role.

On the Contracts Dashboard, use the **Request type** multi-select filter to scope all charts and KPIs to one or more request types: New Contract, Amendment, or Renewal. By default, all three values are selected and the dashboard reflects data for all request types. To reset the filter, select all three values again.

## Contract Workspace benefits

The Contract Workspace enables contract fulfillers to more efficiently handle contract requests.

|Benefit|Feature|
|-------|-------|
|Overview of open contract requests, pending document revision approvals, and contracts that due to expire.|User action widgets|
|Ability to view only the open contract requests that require your immediate attention.|Filtering capabilities|
|More relevant search results with the advanced ServiceNow® AI Search engine.|[AI Search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-config-ai-srch-cntrct-wrkspc.md)|

**Parent Topic:**[Using Contract Management Pro](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-use-cmpro.md)

