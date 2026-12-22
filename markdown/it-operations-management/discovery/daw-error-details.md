---
title: Discovery Admin Workspace Error Details
description: The Error Details page displays the root cause and remediation steps for a specific Discovery error, along with the list of individual error instances associated with that error.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/discovery/daw-error-details.html
release: brazil
product: Discovery
classification: discovery
topic_type: concept
last_updated: "2026-12-22"
reading_time_minutes: 3
keywords: [Discovery, Admin, Workspace]
breadcrumb: [Diagnostics, Discovery Admin Workspace, Exploring Discovery, Discovery, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Discovery Admin Workspace Error Details

The Error Details page displays the root cause and remediation steps for a specific Discovery error, along with the list of individual error instances associated with that error.

To access Discovery error details in Discovery Admin Workspace, navigate to **Workspaces** &gt; **Discovery Admin Workspace** &gt; **Diagnostics** &gt; **Errors**.

**Note:** The capabilities described here are available starting with Discovery Admin Workspace v1.17.0. This page is only accessible when the **sn\_disco\_workspace.enable\_error\_framework** system property is enabled. Specific version requirements are noted for individual features where applicable.

After selecting an error, the header displays key information including the error title, severity, refined code, and category.

\[Omitted image "daw-error-details-overview.png"\] Alt text: Error Details page in Discovery Admin Workspace

## Key features

-   **Overview**

    The Overview tab is the starting point for resolving an error. The **Root cause** section explains what triggered the error, and the **Remediation instructions** section provides the steps to resolve it.

-   **Errors**

    The Errors tab displays the list of individual error instances associated with the refined code. Each instance represents a specific device or schedule where the error occurred.

    Use the filter, **Sort by**, and **Group by** options to apply advanced filtering to the table. The table includes Fixed filters, which are pre-applied and can't be removed or modified. Select **Export** to download the list of error instances in Excel, CSV, JSON, or PDF formats.

    The Errors table includes the following information:

    |Column|Description|
    |------|-----------|
    |IP address / Error key|The IP address or unique key that identifies the affected device or target. Select the hyperlink to view additional details and perform actions on this error in a side panel.|
    |State|The current state of the error instance. Possible values are Open, Closed, and Ignored.|
    |Error re-opened|The number of times this error instance has re-opened after being closed.|
    |Impacted schedule|The Discovery schedule associated with the error instance. Select the schedule name to navigate to its [schedule details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/c_daw-disco-schedule-details.md) page.|
    |Last occurrence|The date and time when the error was most recently detected.|
    |Consecutive \#|The number of consecutive Discovery runs in which this error has occurred.|
    |Refined on|The date and time when the error classification was last refined.|

    Selecting an IP address / Error key hyperlink opens a side panel, as shown in the following image.

    \[Omitted image "daw-error-details-pnl.png"\] Alt text: Error details side panel

    The **Context** section of the panel displays metadata collected during the Discovery run for the affected device, such as probe results, lookup parameters, and CMDB match data. Select the **Actions** drop-down to perform an action on the error instance. The fields and actions in this section vary by error type.

    Starting with Discovery Admin Workspace v1.23.0, users with the discovery\_operator role can change error states using the **Mark error as** drop-down menu. Options in the **Actions** drop-down menu that are restricted to administrators aren't available to these users. For more information, see [Discovery Operator role access](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/daw-discovery-operator-access.md).

    You can also select the ServiceNow Otto icon \(\[Omitted image "now-assist-icon.png"\]\) to open the panel chat and ask Otto to analyze the error code. Otto generates a summary and remediation steps based on the error context.

    **Note:**

    -   ServiceNow Otto for Error Framework \(com.sn\_ef\_gen\_ai\) is available starting with Australia Patch 3 and requires the ServiceNow Otto for Platform \(sn\_genai\_platform\) plugin.
    -   The Error Analysis and Remediation Workflow and Error Analysis and Remediation Agent are enabled by default with the ServiceNow Otto for Error Framework plugin.
    -   To interact with an agent, you must first [Activate the ServiceNow Otto panel standard chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/activate-now-assist-panel.md).

