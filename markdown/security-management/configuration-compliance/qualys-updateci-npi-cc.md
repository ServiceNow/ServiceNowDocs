---
title: Update configuration items with the network partition identifier for the Qualys Integration
description: Update existing configuration items \(CIs\) with the network partition identifier to distinguish Qualys assets that share an IP address but belong to different network partitions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/configuration-compliance/qualys-updateci-npi-cc.html
release: brazil
product: Configuration Compliance
classification: configuration-compliance
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 3
breadcrumb: [Qualys, Integrate, Configuration Compliance, Unified Security Exposure Management, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Update configuration items with the network partition identifier for the Qualys Integration

Update existing configuration items \(CIs\) with the network partition identifier to distinguish Qualys assets that share an IP address but belong to different network partitions.

## Before you begin

Roles required: sn\_vul.access\_setup\_assistant to enable the lookup, and system\_scheduler\_admin to open and run the scheduled job.

## About this task

By default, the application identifies assets using their IP addresses. When multiple Qualys assets share an IP address but have different network IDs, the application identifies them as a single CI in the CMDB.

For example, the following assets share the same IP address but have different network IDs:

|Source|IP address|NETWORK\_ID|Configuration item|
|------|----------|-----------|------------------|
|Qualys Vulnerability Integration: Assets and Fixed and Open Vulnerabilities Integrations|123.12.12.141|03712|CI 1|
|123.12.12.141|03713|CI 1|

To distinguish these assets, enable lookup by network partition for the Qualys Vulnerability Integration. This configuration adds the Network Partition Identifier \[network\_partition\_identifier\] to the CI identification lookup rules, allowing the application to identify assets with the same IP address but different network partition identifiers as separate CIs.

The **Qualys - Update existing discovered items with network partition identifier** scheduled job updates existing discovered items with the network partition identifier and reapplies the CI lookup to them.

The scheduled job does not run automatically. It does nothing until you select the **Enable Lookup By Network Partition** check box in the Setup Assistant.

After enabling lookup by network partition, you can update existing data in either of the following ways:

-   **Run the scheduled job on-demand**

    Execute the scheduled job to update existing discovered items with the network partition identifier and reapply the CI lookup to them.

-   **Wait for the next scheduled imports**

    The next scheduled imports from the Qualys Assets and Fixed and Open Vulnerabilities Integrations use the network partition identifier to identify assets. New CIs are created when an exact match is not found. The associated discovered items, vulnerable items, and detection records are updated with the new CIs.


For example, after enabling lookup by network partition, assets with the same IP address but different network IDs are identified as separate CIs:

|Source|IP address|NETWORK\_ID|CI without network partition identifier lookup|CI with network partition lookup|
|------|----------|-----------|----------------------------------------------|--------------------------------|
|Qualys Vulnerability Integration: Assets and Fixed and Open Vulnerabilities Integrations|123.12.12.141|03712|CI 1|CI 1|
|123.12.12.141|03713|CI 1|CI 2|

## Procedure

1.  Navigate to **Vulnerability Response** &gt; **Setup Assistant** &gt; **Integration Configuration** &gt; **Scanner Integrations**.

2.  Select Qualys Vulnerability Integration.

3.  **Edit** the required integration.

4.  Select **Host Detection Configuration**.

5.  On the **Import Settings** tab, go to the **Lookup By Network Partition** section.

6.  Select the **Enable Lookup By Network Partition** check box.\[Omitted image "qualys-update-by-network-partition.png"\] Alt text: Qualys Lookup By Network Partition check box

7.  Select **Finish**.

8.  To update existing discovered items immediately:

    1.  In the filter navigator, enter `sysauto_script.list`.

    2.  Open **Qualys - Update existing discovered items with network partition identifier**.

    3.  Select **Execute Now**.

    Alternatively, open the scheduled job using the link in the **Lookup By Network Partition** section.


## Result

New imports create CIs by IP address and network ID. If you ran the job, the discovered items that were matched by IP address are updated with the network partition identifier and the CI lookup is reapplied to them.

**Note:** The job does not run on a schedule, and it does nothing unless the check box is selected. If you skip the optional step, only data imported from now on uses the network ID.

