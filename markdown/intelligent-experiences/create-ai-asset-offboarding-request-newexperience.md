---
title: Create offboarding requests for AI assets
description: Create an offboarding request to retire AI assets that are no longer needed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/create-ai-asset-offboarding-request-newexperience.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Managing your AI asset lifecycle, Working with AI asset records, Discover and manage AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Create offboarding requests for AI assets

Create an offboarding request to retire AI assets that are no longer needed.

## Before you begin

**Note:** Users with the sn\_ai\_asset\_mgmt.ai\_asset\_owner role can create offboarding requests for the AI assets that they're assigned to manage and submit them for review. Approving or rejecting a request and completing its offboarding tasks requires the sn\_ai\_governance.ai\_steward role.

Role required: sn\_ai\_asset\_mgmt.ai\_asset\_owner or sn\_ai\_governance.ai\_steward

## About this task

To retire a deployed AI asset, you can initiate the offboarding process by creating and submitting an offboarding request. This triggers the offboarding workflow that assigns tasks to impacted asset owners and updates the status of the AI asset record to **Retired** on completion.

You can create offboarding requests for the following AI asset types:

-   AI systems \(classic, generative, and agentic\)
-   AI models
-   Datasets
-   MCP servers

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Inventory**.

2.  From the list of available assets, open an asset record with a state of **Deployed** and a status of **Approved**.

3.  Initiate the offboarding request by using one of the following navigation options.

    -   Open the asset record, select the **Actions** menu and select **Create offboarding request**.
    -   In the **Lifecycle** tab, go to the **Retire** phase and select **Create offboarding request**.
4.  On the Offboarding form, fill in the fields.

<table id="table_cj4_x5x_g3c"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Asset in review

</td><td>

**Note:** If you initiated the offboarding request from an AI asset record, this field populates automatically.

</td></tr><tr><td>

Due date

</td><td>

Date and time at which the request must be completed.

</td></tr><tr><td>

Justification

</td><td>

Justification for creating the request.

</td></tr></tbody>
</table>    You can't enter a past date as the due date. Enter today's date or a future date.

5.  Select **Save**, the **Actions** menu and, then select **Submit for review**.

6.  In the Submit offboarding request dialog box, select **Submit request**.

    The offboarding workflow is initiated. The **Impacted assets** and the**Offboarding workflow** tabs also appear.


**Parent Topic:**[Managing your AI asset lifecycle](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/manage-lifecycle-newexperience.md)

