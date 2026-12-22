---
title: Explore automations
description: Automation explorer enables you to scan your entire ServiceNow instance and discover relevant automations based on a targeted query. You can filter by automation type, execution time period, and application scope, then onboard high-value automations directly to Automation Center for ROI tracking.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/integrate-applications/automation-center/auto-explorer.html
release: australia
product: Automation Center
classification: automation-center
topic_type: task
last_updated: "2026-03-18"
reading_time_minutes: 3
breadcrumb: [Use, ServiceNow Otto for Automation Center, Use, Automation Center, Workflow Data Fabric]
---

# Explore automations

Automation explorer enables you to scan your entire ServiceNow® instance and discover relevant automations based on a targeted query. You can filter by automation type, execution time period, and application scope, then onboard high-value automations directly to Automation Center for ROI tracking.

## Before you begin

Role required: sn\_ac.automation\_technical\_user

Run the fix script to be able to view the results of the Automation explorer. For information, see [Run fix script to view results](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/automation-center/run-script.md).

**Important:** Beginning with the December 2026 release, this agentic workflow is turned OFF by default. To turn on agentic workflow, use [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/aias-landing.md).

## About this task

You can control how catalog items are onboarded as automations by using the **sn\_ac.auto\_onboarding\_catalog\_items** system property. Users with the sn\_ac.automation\_admin role can edit the property.

-   True: The Summary Configuration for Catalog item flow onboards catalog items automatically, and they appear on the automation dashboard. The dashboard doesn’t display time and cost savings for these items.
-   False \(default\): Catalog items aren’t onboarded automatically. Onboard them manually by using Automation explorer, which provides time and cost savings for each item. When you change the value from true to false, the next flow run removes automatically onboarded records that have no savings. Records with savings and records onboarded in Automation explorer are kept.

If the property was true earlier, the Summary Configuration for Catalog item flow created Automation CI and Automation Attribute records for every catalog item, with time and cost savings of 0.

Cleanup of auto-onboarded automations run in batches. The **sn\_ac.onboarding\_cleanup.batch\_size** property sets the number of records in each batch \(default 500\). The **sn\_ac.onboarding\_cleanup.max\_batches** property sets the maximum number of batches in each run \(default 50\).

## Procedure

1.  If automatic onboarding was turned on earlier, remove the catalog item records that it created.

    You need the sn\_ac.automation\_admin role to change the property.

    1.  Navigate to **All** &gt; **System Properties** &gt; **All properties**.

    2.  Set the **sn\_ac.auto\_onboarding\_catalog\_items** property to false, and then save the change.

    3.  Run the Summary Configuration for Catalog item flow, or wait for the next scheduled run if the flow has a schedule.

    Cleanup runs only if you change the property after the previous completed run of the flow. It removes the catalog item records that have no time or cost savings. It keeps records that have savings and records that you onboarded by using Automation explorer. If cleanup reaches the maximum number of batches, it stops, and the remaining records aren't reviewed in that run.

2.  Navigate to **Workspaces** &gt; **Automation Center Workspace**.

3.  Select the **Automation explorer** tab.

    \[Omitted image "auto-explorer-land.png"\] Alt text: Automation explorer tab

    You can select the automation type card at the outset or select **Discover automations** button. Both actions launch an agent-driven conversation via the ServiceNow Otto panel, which guides you through defining your search criteria step by step

4.  Select your search method.

<table id="choicetable_rrb_zjf_q3c"><tbody><tr><td id="d97456e205">

**If you know the automation type**

</td><td>

Select the relevant automation type card to begin a focused search.

</td></tr><tr><td id="d97456e214">

**If you don't know the automation type**

</td><td>

Select the open-ended search button to launch the ServiceNow Otto panel and start an agent-guided conversation.

</td></tr></tbody>
</table>5.  In the ServiceNow Otto panel, respond to the agent prompts to define your search criteria.

    The agent asks three questions to scope your search:

    1.  Select the automation type you want to search for \(for example, Flows\).

    2.  Select the time period in which the automations were executed \(for example, Last 30 days\).

        You can also enter a custom time value if the predefined options don't meet your requirements.

    3.  Select the application scope for the search \(for example, All\).

    The agent scans your instance within the defined scope and retrieves matching automations. This process may take a few minutes depending on the instance size and search scope.

6.  Select **Show** to view the search results.

    \[Omitted image "auto-show-result.png"\] Alt text: Show results

    The results display all relevant automations on the instance against the search query, including:

    -   AI-estimated cost saving per run.
    -   AI-estimated time saving per run.
    -   An explanation for the AI-generated estimates.
7.  Select one or more automations to estimate the value \(time and cost saved\) and then onboard.

    Use the check-boxes next to each automation, and select **Estimate value**, and **Onboard**. Review the cost and time saving estimates and the accompanying AI explanation to make your decision.

    \[Omitted image "auto-esti-onboard.png"\] Alt text: Estimate value of automations and onboard them


## Result

The selected automations are onboarded to Automation Center. Their cost savings and time savings are now tracked and visible in the Automation Center Value dashboard.

## What to do next

After onboarding, monitor the ROI of your automations in the Automation Center Value dashboard. You can return to Automation explorer at any time to discover additional automations or refine your search criteria.

**Parent Topic:**[Using ServiceNow Otto for Automation Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/automation-center/use-now-assist.md)

