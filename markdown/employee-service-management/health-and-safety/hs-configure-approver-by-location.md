---
title: Configure the chemical request approver based on location
description: Configure approvers according to the location name entered on the chemical request form. Multiple approvers can be associated with a single location.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/health-and-safety/hs-configure-approver-by-location.html
release: brazil
product: Health and Safety
classification: health-and-safety
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 1
breadcrumb: [Configure the chemical request approval flow, Configure, Health and Safety Environmental Management, Health and Safety, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure the chemical request approver based on location

Configure approvers according to the location name entered on the chemical request form. Multiple approvers can be associated with a single location.

## Before you begin

Role required: admin

## About this task

The **Chemical request location approvers** decision table determines who approves a chemical request. When a chemical manager submits a request for approval, the approval flow compares the request location with this table. The approver from the matching row is then assigned.

The table also lists a default approver in the **Default result** row. The default approver is assigned when no row matches the request location or when the request contains an empty location.

The decision table includes sample location rows and a default approver installed with the application. Review these rows and change or remove them to match your locations and active users who can approve requests.

## Procedure

1.  Navigate to **All** &gt; **System definition** &gt; **Decision tables** and then select **Chemical request location approvers**.

2.  Select **Create Draft** and select **Add new decision row** under the **Decision table**.

3.  In the **Chemical request** column, add the name of a location.

4.  In the **Approver** column, add the name of an approver for the new location.

5.  To set the default approver, change the approver in the **Default result** row to an active user you want.

6.  Select **Save**.

7.  Select **Publish** and then select **Publish** in the modal dialogue.


## Result

The chemical request is assigned to the approver named for the location on the request. If no row matches the location, or the location is empty, the request is assigned to the default approver.

**Parent Topic:**[Configure the chemical request approval flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety/hs-modify-approval-flow-environmental-mgmt.md)

