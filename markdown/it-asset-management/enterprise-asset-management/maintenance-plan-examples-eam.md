---
title: Maintenance plan examples in Enterprise Asset Management
description: Review example maintenance plans to see how you can manage and schedule routine maintenance work for different asset types.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/enterprise-asset-management/maintenance-plan-examples-eam.html
release: brazil
product: Enterprise Asset Management
classification: enterprise-asset-management
topic_type: reference
last_updated: "2026-11-30"
reading_time_minutes: 3
keywords: [Enterprise Asset Management, EAM, maintenance plans]
breadcrumb: [Create a maintenance plan for your enterprise assets, Manage work orders for your enterprise assets, Enterprise Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Maintenance plan examples in Enterprise Asset Management

Review example maintenance plans to see how you can manage and schedule routine maintenance work for different asset types.

## Define a maintenance plan for a monthly electrocardiogram \(ECG\) inspection

To manage and schedule a monthly inspection for specific ECG machines, define a maintenance plan with a duration-based maintenance schedule. In this example, the maintenance plan includes filter conditions that target medical assets with the M10110 and M10111 asset tags.

1.  From the Enterprise Asset Workspace, open the Work management view.
2.  On the **Maintenance plans** tab, select **New**.

    The Select target asset table dialog box opens.

3.  From the **Asset table** drop-down list, select **Medical asset**.
4.  Select **Create**.
5.  On the Create New Maintenance Plan form, fill in the fields as follows:
    -   **Name**: Set this field to `ECG Planned Maintenance`.
    -   **Short description**: Set this field to `Inspection of calibrations, cables, electrical safety, and software updates.`.
    -   **Active**: Select this check box.
    -   **Task creation policy**: Set this field to **Leave alone**.
    -   **Filter condition**: Add a condition set for **Asset tag is M10110 or Asset tag is M10111**.
    -   **Apply to new matching records**: Select this check box.
6.  Select **Save**.
7.  On the new maintenance plan record, select the **Maintenance Schedules** tab.
8.  Select **New**.
9.  On the Create New Maintenance Schedule form, fill in the fields as follows:
    -   **Name**: Set this field to `ECG Monthly Inspection`.
    -   **Short description**: Set this field to `ECG monthly inspection`.
    -   **Trigger**: Set this field to **Duration**.
    -   **Active**: Select this check box.
    -   **Trigger type**: Set this field to **Monthly**.
    -   **Due day of month**: Set this field to `26`.
    -   **Due time**: Set the **Hours** field to `09`. Set both the **Minutes** and **Seconds** fields to `00`.
    -   **Lead time**: Set this field to `2`.
10. Select **Save**.

## Define a maintenance plan for a weekly diesel generator inspection

To manage and schedule a weekly inspection for specific diesel generators, define a maintenance plan with a duration-based maintenance schedule. In this example, the maintenance plan includes filter conditions that target industrial assets with the I10034 and I10035 asset tags.

1.  From the Enterprise Asset Workspace, open the Work management view.
2.  On the **Maintenance plans** tab, select **New**.

    The Select target asset table dialog box opens.

3.  From the **Asset table** drop-down list, select **Industrial asset**.
4.  Select **Create**.
5.  On the Create New Maintenance Plan form, fill in the fields as follows:
    -   **Name**: Set this field to `Generator Planned Maintenance`.
    -   **Short description**: Set this field to `Inspection of fluid levels, leaks, battery charger, control panel, and alarms.`.
    -   **Active**: Select this check box.
    -   **Task creation policy**: Set this field to **Leave alone**.
    -   **Filter condition**: Add a condition set for **Asset tag is I10034 or Asset tag is I10035**.
    -   **Apply to new matching records**: Select this check box.
6.  Select **Save**.
7.  On the new maintenance plan record, select the **Maintenance Schedules** tab.
8.  Select **New**.
9.  On the Create New Maintenance Schedule form, fill in the fields as follows:
    -   **Name**: Set this field to `Generator Weekly Inspection`.
    -   **Short description**: Set this field to `Generator weekly inspection`.
    -   **Trigger**: Set this field to **Duration**.
    -   **Active**: Select this check box.
    -   **Trigger type**: Set this field to **Weekly**.
    -   **Due day of week**: Set this field to **Monday**.
    -   **Due time**: Set the **Hours** field to `07`, the **Minutes** field to `30`, and the **Seconds** field to `00`.
    -   **Lead time**: Set this field to `1`.
10. Select **Save**.

