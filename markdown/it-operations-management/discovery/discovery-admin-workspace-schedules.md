---
title: Discovery Admin Workspace Schedules
description: The Schedules page provides a single place to monitor Discovery performance, efficiently manage schedules and statuses, and set up new IP-based or Cloud Discovery schedules.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/discovery/discovery-admin-workspace-schedules.html
release: brazil
product: Discovery
classification: discovery
topic_type: concept
last_updated: "2026-11-16"
reading_time_minutes: 9
keywords: [Discovery, Admin, Workspace]
breadcrumb: [Discovery Admin Workspace, Exploring Discovery, Discovery, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Discovery Admin Workspace Schedules

The Schedules page provides a single place to monitor Discovery performance, efficiently manage schedules and statuses, and set up new IP-based or Cloud Discovery schedules.

To access the Discovery Admin Workspace Schedules page, navigate to **Workspaces** &gt; **Discovery Admin Workspace** &gt; **Schedules**.

**Note:** The capabilities described here are available starting with Discovery Admin Workspace v1.19.0. Specific version requirements are noted for individual features where applicable.

Starting with v1.23.0, users with the discovery\_operator role can view schedules and their status, but can't create or delete schedules. The **Quick Discovery** and **New Discovery** options aren't available to these users. For more information, see [Discovery Operator role access](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/daw-discovery-operator-access.md).

## Key features

-   **Quick Discovery option**

    Enables you to perform an IP-based discovery in just a few steps. Enter IP addresses, choose the MID selection method, pick the MID Server, and run the discovery.

    You can enter a single IP address, multiple IP addresses, an IP address range, or an IP network.Starting with v1.24.0, you can separate multiple IP addresses with commas, spaces, or new lines, or paste a list of IP addresses copied from an export.

    The **Quick Discovery** option is available from any tab on the **Schedules** page.

-   **New Discovery option**

    Enables you to choose how you want to discover your resources, either through IP-based or Cloud-based discovery. The **New Discovery** option is available from any tab on the **Schedules** page.

    Enables you to choose how you want to discover your resources, through IP-based, Cloud, or Certificate discovery. The **New Discovery** option is available from any tab on the **Schedules** page.

    **Note:** Certificate discovery is available in Discovery Admin Workspace starting with v1.20.8 and requires the Brazil, Australia, or Zurich release starting with Patch 8. Starting with v1.23.0, the **Certificate discovery** option is available only when Certificate Inventory and Management is installed.

-   **Overview tab**

    The **Schedules overview** section enables you to make data-driven decisions through powerful visualizations.

    **Note:** You can configure the time scale reflected in the displayed counts on the [Settings]() page.

    Select the **More Options** icon \(\[Omitted image "icon-menu-sow.png"\]\), then select **Refresh** to refresh the data for each visualization in this section.

<table id="table_cb2_yjv_fsb"><thead><tr><th>

Report title

</th><th>

Type

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Active schedules

</td><td>

Indicator

</td><td>

Displays the total number of IP-based and Cloud Discovery schedules that are configured and enabled to run on a recurring basis.

</td></tr><tr><td>

Schedules completed without anomalies

</td><td>

Indicator

</td><td>

Displays the number of IP-based and Cloud Discovery schedules that were completed without anomalies in a certain time period.**Important:** This count only displays when anomaly detection is turned on. If anomaly detection is turned off, select **Turn on** to be redirected to the [Settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/discovery-admin-workspace-setup.md) page.

</td></tr><tr><td>

X day schedule trends

</td><td>

Line chart

</td><td>

Displays Discovery schedule trends over a certain time period. Schedules that failed to run are marked as critical anomalies. Schedules that have a low CI discovery rate are marked as major anomalies. Schedules that have a long run time or have a high error count are marked as minor anomalies.The timeline displays events that occurred during the schedule. Use the magnifying glass icon \( \[Omitted image "zoom-in-magnify.png"\] Alt text: magnifying glass icon\) or scroll to zoom in on the timeline and hover over the indicator to expose event details. You can toggle event indicators on and off using the **Show legend** feature.

Select **View discovery status** to view the status of all scheduled IP-based and Cloud discoveries.

Select **View anomalies** to view anomalous schedules.

</td></tr><tr><td>

Schedules by location

</td><td>

Map

</td><td>

Displays Discovery schedules by location.Select an area of the map to view Discovery schedules in the region selected.

</td></tr><tr><td>

Schedules with anomalies

</td><td>

Bar chart

</td><td>

Displays Discovery schedules with anomalies detected in a certain time period, indicating the schedules that failed, had a low CI discovery rate, had increased error counts, or had long run times. Select the number or **View all** to view the anomalous schedules.

**Important:** This count only displays when anomaly detection is turned on. For more information, see [Discovery Admin Workspace Settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/discovery-admin-workspace-setup.md).

</td></tr><tr><td>

Errors by category

</td><td>

Donut chart

</td><td>

Displays the count of all Discovery errors by category.Select a category to add or remove it from the chart. Select **View details** to view a list of all errors from all discoveries.

</td></tr></tbody>
</table>-   **IP-based discovery tab**

    Provides a centralized view for monitoring and managing IP‑based Discovery schedules and coverage.

    Depending on your IPv6 IP Address Management \(IPAM\) integration, items that require attention are displayed. These items include IPs not covered by Discovery schedules and schedules that were auto-created from IPAM that require activation. Select **Review missing coverage** to access the [CMDB Coverage](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/cmdb-coverage.md) page where you can view coverage analysis results and create Discovery schedules from IP Ranges. If you haven't enabled auto-created Discovery schedules via IPAM, select **Review in Settings** to access the [Discovery Admin Workspace Settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/discovery-admin-workspace-setup.md) page. When auto‑created schedules are enabled, a notification displays the number of Discovery schedules that require activation. Select **View and activate schedules** to open the Auto‑created schedules page. For details on activating these schedules, see [Activate auto-created Discovery schedules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/activate-auto-disco-schedule.md). For more information about IPv6 IPAM integration, see [IPAM Discovery integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/ipv6-ipam-disco-integration.md).

    For users who have the discovery\_operator role, items that require attention aren't displayed, including the **Review missing coverage** option and, depending on your IPAM configuration, the **Review in Settings** or **View and activate schedules** option.

    Select **View Inventory** to open the IP inventory page. On the IP inventory page, you can manage the IP ranges, networks, and IPAM data that Discovery relies on. For more information, see [Discovery Admin Workspace IP inventory](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/daw-ip-inventory.md).

    Select a Discovery schedule from the table to view extensive details and update schedule field parameters. For more information, see [Discovery Admin Workspace schedule details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/c_daw-disco-schedule-details.md).

-   **Cloud discovery tab**

    Gives you quick access to all of your cloud-based Discovery schedules.

    Select a Discovery schedule from the table to view extensive details and update schedule field parameters. For more information, see [Discovery Admin Workspace schedule details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/c_daw-disco-schedule-details.md).

-   **Certificate Discovery tab**

    Provides a centralized view for monitoring and managing certificate Discovery schedules. Depending on the state of your schedules, items that require attention are displayed. Select **Review that list of IP-based schedules** to open the IP-based discovery tab. To resolve certificate schedule errors, select **Review schedules** to open the [Diagnostics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/discovery-admin-workspace-diagnostics.md) page. To review discovered certificates, select **Go to Certificate Management Workspace** to access the Certificate Inventory and Management Workspace.

    Discovery Admin Workspace offers two methods for certificate discovery:

    -   Port scans: Collects certificates from devices that have listening ports found during your existing IP-based Discovery schedules. For more information, see [Run Certificate Discovery via port scans in Discovery Admin Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/daw-discover-certs-port.md).
    -   URL scans: Collects certificates from a list of URLs that you specify in a new certificate Discovery schedule. For more information, see [Run Certificate Discovery via URL scans in Discovery Admin Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/daw-discover-certs-url.md).
    Select a Discovery schedule from the table to view extensive details and update schedule field parameters. For more information, see [Discovery Admin Workspace schedule details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/c_daw-disco-schedule-details.md).

    **Note:** Certificate discovery is available in Discovery Admin Workspace starting with v1.20.8 and requires the Brazil, Australia, or Zurich release starting with Patch 8. Starting with v1.23.0, Certificate Inventory and Management isn't installed with Discovery Admin Workspace. The **Certificate Discovery** tab is disabled until Certificate Inventory and Management is installed.

-   **Discovery status tab**

    Shows the status of scheduled discoveries. You can select a Discovery status number to view detailed information. For more details, see [Discovery Admin Workspace status details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/daw-disco-status-details.md).


**Related topics**  


[Create an IP-based Discovery schedule in Discovery Admin Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/t-dawCreateNewDiscoSchedule.md)

[Create an Alibaba Cloud Discovery schedule in Discovery Admin Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/create-alibaba-schedule-DAW.md)

[Create an AWS Discovery schedule in Discovery Admin Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/create-AWS-schedule-DAW.md)

[Create an Azure Discovery schedule in Discovery Admin Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/create-azure-schedule-DAW.md)

[Create a GCP Discovery schedule in Discovery Admin Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/create-gcp-schedule-DAW.md)

[Create an IBM Discovery schedule in Discovery Admin Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/create-ibm-schedule-DAW.md)

[Create an OCI Discovery schedule in Discovery Admin Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/create-oci-schedule-DAW.md)

[Create an OpenStack Discovery schedule in Discovery Admin Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/create-openstack-schedule-DAW.md)

[Create an oVirt Discovery schedule in Discovery Admin Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/create-ovirt-schedule-DAW.md)

[Create a VMware Discovery schedule in Discovery Admin Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/create-vmware-schedule-DAW.md)

