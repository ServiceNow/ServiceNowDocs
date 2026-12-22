---
title: Renew workplace contract in Workplace Central
description: Renew a workplace contract after you have created it, when it is approaching expiration, or when it has expired.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/workplace-lease-administration/wpc-renew-lease-workplace-contracts.html
release: brazil
product: Workplace Lease Administration
classification: workplace-lease-administration
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Manage workplace contracts from Workplace Central, Manage, Workplace Lease Administration, Workplace Service Delivery, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Renew workplace contract in Workplace Central

Renew a workplace contract after you have created it, when it is approaching expiration, or when it has expired.

## Before you begin

Role required: sn\_wsd\_la.workplace\_central\_user, sn\_wsd\_la.manager or sn\_wsd\_la.admin

## About this task

You will receive an email notification when contracts are close to their expiration date.

You can renew a contract that meets the following conditions:

-   The state is Active or Expired
-   The substate is None or Rejected

## Procedure

1.  Navigate to **Workspaces** &gt; **Workplace Central**.

2.  Select **Lease Administration**.

3.  Select a contract in **Active** or **Expired** state.

4.  Click **Renew**.

5.  On the form, fill in the fields.

<table id="table_l2j_qkr_gr"><thead><tr><th>

Field

</th><th>

Descriptions

</th></tr></thead><tbody><tr><td>

Approver

</td><td>

User to approve or reject the contract.

</td></tr><tr><td>

Options

</td><td>

Length of time for the renewal in years.

</td></tr><tr><td>

Renewal Start Date

</td><td>

Date on which the renewed contract takes effect.

</td></tr><tr><td>

Renewal End Date

</td><td>

Date on which the renewed contract expires.

</td></tr><tr><td>

Cost Adjustment Type

</td><td>

Type of cost adjustment applied to the renewed contract. The available values are None, Fixed, Manual, or CPI.

</td></tr><tr><td>

Cost adjustment amount

</td><td>

Numerical increase or decrease in price of the renewed contract. A negative number indicates a decrease in price.

 You can specify a value for **Cost Adjustment** or **Cost Adjustment Percentage** but not both.

</td></tr><tr><td>

Cost Adjustment Percentage

</td><td>

Percentage increase or decrease in the price of the renewed contract. A negative percentage indicates a decrease in price.

 You can specify a value for **Cost Adjustment** or **Cost Adjustment Percentage** but not both.

</td></tr></tbody>
</table>6.  Save your changes.

    -   To save all entered data, select **Submit for Review**.

        The contract is sent to the specified approver and the substate is changed to Under Review.

    -   To save the entered data, select **Save**.

        You can submit the contract for renewal later. The substate is changed to Awaiting Review.

7.  Change any information on the Contract form.

8.  Click **Save**.


## What to do next

If you selected the **Save** option, ensure that you click **Renew** when you’re ready to submit the contract renewal for approval.

**Parent Topic:**[Manage workplace contracts from Workplace Central](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-lease-administration/manage-contracts-from-wpc.md)

**Related topics**  


[Adjust workplace contract in Workplace Central]()

[Cancel workplace contract in Workplace Central]()

