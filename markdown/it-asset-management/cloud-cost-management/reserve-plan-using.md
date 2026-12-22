---
title: Reduce resource cost with Commitments
description: View the Reserved Instances \(RI\) report, implement recommendations, and configure processes to convert on-demand payment plans to reservation plans, and save the cost of your resources.Configure Commitments processes and specify the amount of potential savings that triggers notifications.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/cloud-cost-management/reserve-plan-using.html
release: brazil
product: Cloud Cost Management
classification: cloud-cost-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Use, Cloud Cost Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
solution_area: IT
solution_area_id: SOLU055
---

# Reduce resource cost with Commitments

View the Reserved Instances \(RI\) report, implement recommendations, and configure processes to convert on-demand payment plans to reservation plans, and save the cost of your resources.

Refine your results for the Reserved Instances report using filters such as payment option, term, and look back period.

\[Omitted image "reservation-ws.png"\] Alt text: Commitments page in Optimization view.

|Chart|Description|
|-----|-----------|
|Upfront cost to reserve|Upfront cost if all committed recommendations were applied.|
|Breakdown by resource type|Percentage of resources that were used and that weren’t used in the last 30-day period.|
|Potential savings by service category|Monthly savings to expect when all committed recommendations are applied.|

<table id="table_jrn_f2d_qxb"><thead><tr><th>

Recommendation tab

</th><th>

Description

</th><th>

Available selections on selected recommendations

</th></tr></thead><tbody><tr><td>

New

</td><td>

Resources that would benefit most in commitments. Review the list and decide the conversion to commitments. You can convert by moving a resource to one of the other tabs by selecting the appropriate action.

</td><td>

-   Accept
-   Decline

</td></tr><tr><td>

Accepted

</td><td>

Resources that are converted to commitments. After a resource is moved to the **Accepted** tab, it won't reappear on the **New** tab.

</td><td>

Decline

</td></tr><tr><td>

Declined

</td><td>

Resources that aren’t converted to commitments. After a resource is moved to the **Declined** tab, it won't reappear on the **New** tab.

</td><td>

Accept

</td></tr></tbody>
</table>**Important:** When you move a resource to the **Accepted** or **Declined** tab, the Cloud Cost Management application doesn't perform any action. You can change payment plans on the provider management interface.

Google Cloud recommendations are updated periodically and might not show the latest suggestions until the console is manually refreshed. In contrast, Cloud Cost Management fetches recommendations via API, ensuring it has the most current data. This difference can sometimes cause Google Cloud RI recommendations in Cloud Cost Management to diverge from what's shown in the Google Cloud console. A manual refresh is required to see the latest recommendations.

[Configure Commitments operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/cloud-cost-management/reserve-plan-using.md) by selecting **Settings**.

**Parent Topic:**[Using Cloud Cost Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/cloud-cost-management/using-cloud-insights.md)

## Configure Commitments operations

Configure Commitments processes and specify the amount of potential savings that triggers notifications.

### Before you begin

Run Discovery on each service account.

Ensure that the Billing Download job has completed for each provider.

Role required: insights\_admin and insights\_owner

### Procedure

1.  Navigate to **Cloud Cost Management Workspace** &gt; **Optimization** &gt; **Commitments**.

2.  On the Reserved Instances page, select **Settings**.

3.  On the form, fill in the fields:

<table id="table_qnq_v3t_tgb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Enable Reserved Instance

</td><td>

Option for enabling Reserved Instance activities. Clearing the check box disables Commitments operations.

 Default: Enabled

</td></tr><tr><td>

Notify when potential reserved instance savings exceed \(%\) of total spends

</td><td>

Percentage of overall cloud spends for potential savings on reserved savings that should trigger an email notification to the users or groups that you specify.

 The value is calculated using the amount that could be saved if all the Commitments recommendations are followed.

 The default value of **15** means that notifications are sent only when the savings for potential reserved instances are greater than 15% of total costs.

</td></tr><tr><td>

Do not recommend if savings are below threshold

</td><td>

Minimum cost, as calculated over the Lookback period, to use when deciding whether to recommend a Commitment for a resource.

 For example, a setting of ¥100 means that the app should ignore any Reservation/Saving plan recommendation that would result in less than ¥100 in savings.

</td></tr><tr><td>

Notify groups/Notify users

</td><td>

Users or groups to notify by email when the spend for potential reserved instance savings exceed the specified percentage of overall cloud spend. For information on configuring the email, see [Create an email template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_CreateAnEmailTemplate.md).

</td></tr><tr><td class="sub-head" colspan="2">

**Default Filter Settings**

</td></tr><tr><td>

Payment option

</td><td>

Sets the selected payment option as the default filter on the Commitments page.

</td></tr><tr><td>

Term

</td><td>

Sets the selected term as the default filter on the Commitments page.

</td></tr><tr><td>

Look back period

</td><td>

Sets the selected look back period as the default filter on the Commitments page.

</td></tr></tbody>
</table>4.  Select **Save**.


### What to do next

To view the changes, rerun the Billing Download job.

