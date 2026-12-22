---
title: Asset Management Executive Dashboard
description: Use the Asset Management Executive Dashboard to gain visibility into critical KPIs for Hardware Asset Management, Software Asset Management, and Cloud Cost Management applications via a single dashboard.The Sustainable IT dashboard helps you track the environmental impact of your IT assets and displays a variety of information to gauge the sustainability impact of the hardware assets of an organization easily.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/hardware-asset-management/asset-mgmt-exec-dash.html
release: brazil
product: Hardware Asset Management
classification: hardware-asset-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 5
breadcrumb: [Explore, Hardware Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
solution_area: IT
solution_area_id: SOLU055
---

# Asset Management Executive Dashboard

Use the Asset Management Executive Dashboard to gain visibility into critical KPIs for Hardware Asset Management, Software Asset Management, and Cloud Cost Management applications via a single dashboard.

To access the Asset Management Executive dashboard, you must either have Software Asset Management or Hardware Asset Management in your ServiceNow instance.

To view the Asset Management Executive dashboard, navigate to **Asset Executive Workspace** &gt; **Asset Management Executive Dashboard**. A user with the role of sn\_itam\_common.asset\_exec can access the dashboard.

\[Omitted image "itam-exec-dashboard.png"\] Alt text: Asset Management Executive Dashboard

You can filter the results in the dashboard by product, domain, or by both product and domain. If you filter by domain, the filter gets applied to all the widgets. If you filter by product, since some widgets are applicable for certain products, the filter isn’t applied to all the widgets.

After you select a filter, a blue box gets displayed on the right side of each widget displaying one of the numbers:

-   0: Indicates that no filter is applied to a widget.
-   1: Indicates that only one filter is applied to a widget.
-   2: Indicates that both the filters are applied to a widget.

**Note:** To use the domain filter, you must activate the plugins: com.glide.domain.msp\_extensions.installer and com.snc.pa.domain\_support.

The schedule job, **Asset Management - Populate KPI aggregate table**, runs daily to update the data on the dashboard. To view the latest data for a widget, select the widget to display the list view page.

The dashboard widgets vary depending on the application plugins that you've activated in your instance. The widgets available with each application are listed in the following table:

<table id="table_q1p_tng_mxb"><thead><tr><th>

Widget

</th><th>

Software Asset Management

</th><th>

Hardware Asset Management

</th><th>

Cloud Cost Management

</th></tr></thead><tbody><tr><td>

Total spend

</td><td>

Total cost of all entitlements for all products.

 Source table: License Metric Results \[samp\_license\_metric\_result\].

</td><td>

Total cost of all hardware assets whose status is either **In stock**, **In use**, **In maintenance**,or **In transit**

 Source table: Hardware \[alm\_hardware\].

</td><td>

Total active cost of all cloud resources.

 Source table: Spend Report Daily Aggregated Cost \[sn\_cld\_spend\_core\_daily\_aggregated\_cost\].

</td></tr><tr><td>

Actual savings

</td><td>

Total yearly savings for all products. This value is calculated as the total savings from closed complete reclamation candidates.

 Source table: Removal Candidate \[samp\_sw\_reclamation\_candidate\].

</td><td>

Not applicable

</td><td>

This value is calculated as the monthly savings on cloud resources.

**Note:** This widget gets displayed only if you have the Software Asset Management application installed on your instance.

 Source table: Cloud Insights Rightsizing Recommendation Automatics \(sn\_clin\_core\_rs\_recommendation\_automatic\) where State = Completed.

</td></tr><tr><td>

Potential savings

</td><td>

Cost saved if removal candidates are reclaimed.

 Source table: Removal Candidate \[samp\_sw\_reclamation\_candidate\].

</td><td>

Not applicable

</td><td>

Total of potential savings on a monthly basis on cloud rightsizing, cloud unused machines, cloud reservations, and cloud business hours.

**Note:** This widget appears only if you have the Software Asset Management application installed on your instance.

 Source tables:

-   Cloud Insights Rightsizing Recommendation Automatics \[sn\_clin\_core\_rs\_recommendation\_automatic\].
-   Cloud Insights Unused Recommendation \[sn\_clin\_core\_rs\_unused\_recommendation\].
-   Reserved Instance Recommendation \[sn\_clin\_core\_ri\_recommendation\].

</td></tr><tr><td>

Assessment fulfillment time

</td><td>

Fulfillment time bar graph of software requests from the Service Catalog. The graph shows the number of requests and the number of days taken to close those requests in the ranges of 0-5, 6-10, 11-20, 21-30, 31+ days.

 Source table: Asset fulfillment time \[asset\_fulfillment\_time\].

</td><td>

Fulfillment time bar graph of hardware requests from the Service Catalog. The graph shows the number of requests and the number of days taken to close those requests in the ranges of 0-5, 6-10, 11-20, 21-30, 31+ days.

 Source table: Asset fulfillment time \[asset\_fulfillment\_time\].

</td><td>

Not applicable

</td></tr><tr><td>

Completed software success goals

</td><td>

Number of success goals completed for the Software Asset Management application.

 Source table: SAM Success Goal \[samp\_success\_goal\].

**Note:** This widget is available only when the Software Asset Workspace \(sn\_sam\_workspace\) store application is installed.

</td><td>

Not applicable

</td><td>

Not applicable

</td></tr><tr><td>

Completed hardware success goals

</td><td>

Not applicable

</td><td>

Number of success goals completed for the Hardware Asset Management application.

 Source table: HAM Success Goal \[sn\_hamp\_success\_goal\]

**Note:** This widget is available only when Hardware Asset Management \(sn\_hamp\) is installed.

</td><td>

Not applicable

</td></tr><tr><td>

Software success savings

</td><td>

Actual savings from completed success goals.

 Source table: SAM Success Goal \[samp\_success\_goal\].

**Note:** This widget is available only when the Software Asset Workspace \(sn\_sam\_workspace\) store application is installed.

</td><td>

Not applicable

</td><td>

Not applicable

</td></tr><tr><td>

Hardware success savings

</td><td>

Not applicable

</td><td>

Actual savings from completed success goals.

 Source table: HAM Success Goal \[sn\_hamp\_success\_goal\]

**Note:** This widget is available only when Hardware Asset Management \(sn\_hamp\) is installed.

</td><td>

 

</td></tr><tr><td>

Missing hardware assets

</td><td>

Not applicable

</td><td>

Count of missing, lost, or stolen hardware assets.

 Source table: Missing Hardware Assets \[missing\_hardware\_assets\].

</td><td>

Not applicable

</td></tr><tr><td>

Software true-up cost

</td><td>

Cost of the products actually being used.

 Source table: Product Results \[samp\_product\_result\].

</td><td>

Not applicable

</td><td>

Not applicable

</td></tr><tr><td>

Expiring contracts in 90 days

</td><td>

Count of software contracts that are going to expire in the next 90 days.

**Note:** If the Software Asset Management application and the Hardware Asset Management application both exist in your instance, then this widget shows the total number of software and hardware contracts together; not individual contracts for software and hardware.

</td><td>

Count of hardware contracts that are going to expire in the next 90 days.

**Note:** If Software Asset Management and Hardware Asset Management both exist in your instance, then this widget shows the total number of software and hardware contracts together; not individual contracts for software and hardware.

</td><td>

Not applicable

</td></tr><tr><td>

Assets pulled from pool vs net new purchase

</td><td>

Bar charts representing the number of requests for software assets being fulfilled from your inventory versus creating purchase orders for new assets.

**Note:** Ensure that the Procurement \(com.snc.procurement\) plugin is activated in your instance to view software-related data for this widget.

 Source tables:

-   Pool assets: Assigned Allocations \[alm\_licenses\_assigned\].
-   Net new assets: Purchase order line items \[proc\_po\_item\].

</td><td>

Bar charts representing the number of requests for hardware assets being fulfilled from your inventory versus creating purchase orders for new assets.

 Source tables:

-   Pool assets: Consume Asset Task \[consume\_asset\_task\].
-   Net new assets: Purchase order line items \[proc\_po\_item\].

</td><td>

Bar charts representing the number of assets used from your inventory versus new assets being procured via purchase orders.

 Source tables:

-   Pool assets: Spend Report Monthly Cost \[sn\_cld\_spend\_core\_monthly\_cost\].
-   Net new assets: Purchase order line items \[proc\_po\_item\].

</td></tr><tr><td>

End of life models in next 90 days

</td><td>

Number of software models that are reaching their end of life in the next 90 days.

-   End of life
-   End of support
-   End of extended support

 Source table: Software Lifecycle Report \[sam\_sw\_product\_lifecycle\_report\].

</td><td>

Number of hardware models that are reaching their end of life in the next 90 days.

-   End of life
-   End of support
-   End of extended support

 Source table: Hardware model \[cmdb\_hardware\_model\_lifecycle\].

</td><td>

Not applicable

</td></tr></tbody>
</table>**Parent Topic:**[Exploring Hardware Asset Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/exploring-ham.md)

## Sustainable IT dashboard

The Sustainable IT dashboard helps you track the environmental impact of your IT assets and displays a variety of information to gauge the sustainability impact of the hardware assets of an organization easily.

You must install the Sustainable IT plugin \(sn\_esg\_sustain\) to view the Sustainable IT dashboard. For more information about the activating the Sustainable IT plugin, see [Activate the Sustainable IT plugin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/environmental-social-governance/activate-the-sustainable-it-plugin.md).

To know more about the Sustainable IT dashboard data for your hardware assets, see [Sustainable IT dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/environmental-social-governance/sustainable-it-dashboard.md).

