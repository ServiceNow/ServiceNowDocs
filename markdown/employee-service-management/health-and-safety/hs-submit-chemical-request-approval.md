---
title: Submit a chemical request for approval
description: A chemical manager reviews a chemical request received from the employee and submits it for approval by the approver.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/health-and-safety/hs-submit-chemical-request-approval.html
release: brazil
product: Health and Safety
classification: health-and-safety
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 1
breadcrumb: [Chemical management, Use, Health and Safety Environmental Management, Health and Safety, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Submit a chemical request for approval

A chemical manager reviews a chemical request received from the employee and submits it for approval by the approver.

## Before you begin

Role required: sn\_hs\_chm.manager

## About this task

The approver is selected from the **Chemical request location approvers** decision table based on the location selected in the chemical request. The approver is the user added for that location in the decision table. If no row in the table matches the request location or when the request contains an empty location, the default approver in the decision table is assigned. For more information on setting up the approval flow, see [Configure the chemical request approver based on location](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety/hs-configure-approver-by-location.md).

## Procedure

1.  Navigate to **All** &gt; **Health and Safety** &gt; **Health and Safety Workspace**.

2.  In the primary navigation, select **Environmental Management** \(\[Omitted image "icon-hs-envt-mgmt.png"\] Alt text: environmental management\) icon.

3.  Select a chemical request with the pending review status.

4.  In the **Chemical requests** list, select **All**.

5.  In the **Details** tab, review the information provided by the chemical requester to ensure that it is correct and complete any missing details.

    For example, the **Manufacturer** field enables you to update the manufacturer name or use the **Attach file** option to attach a safety data sheet \(SDS\).

6.  In the **Assigned to** field, select the approver.

    The names in the **Assigned to** field appear based on the approval flow that is configured for the location in the chemical request.

7.  Select **Save**.

8.  Select the **Submit for approval** button.


## Result

-   The approver list can be viewed in the **Approvers** tab of the chemical request record.
-   The approver assigned to the chemical request can view this request under **My Tasks** in the Employee Center for approval.

**Parent Topic:**[Chemical management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety/hs-using-chemical-management.md)

