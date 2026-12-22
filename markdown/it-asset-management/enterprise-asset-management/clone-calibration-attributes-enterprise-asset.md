---
title: Clone a calibration attribute to an enterprise asset
description: Clone an existing calibration attribute to an enterprise asset to add a calibration attribute with similar settings.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/enterprise-asset-management/clone-calibration-attributes-enterprise-asset.html
release: brazil
product: Enterprise Asset Management
classification: enterprise-asset-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Create and manage enterprise assets, Managing enterprise models and assets, Enterprise Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Clone a calibration attribute to an enterprise asset

Clone an existing calibration attribute to an enterprise asset to add a calibration attribute with similar settings.

## Before you begin

Role required: sn\_eam.enterprise\_admin or sn\_eam.enterprise\_asset\_manager

## Procedure

1.  From the Enterprise Asset Workspace, open the Enterprise asset estate view.

2.  Select either the **All enterprise** tab or the tab for a specific enterprise asset category, such as **Facility assets**.

3.  From the list of available enterprise assets, select the enterprise asset that you want to clone a calibration attribute to or from.

4.  On the **Calibration attributes** tab of the enterprise asset record, use one of the following options to clone a calibration attribute:

    -   To clone a calibration attribute from this enterprise asset to another enterprise asset, use the following steps:
        1.  From the list of available calibration attributes, select the check box for the calibration attribute that you want to clone.
        2.  Select **Clone to assets**.

        3.  In the Select assets dialog box, select the **Clone as active** check box to automatically set the cloned calibration attribute to active.
        4.  Select the check box for the enterprise asset that you want to clone the calibration attribute to.
        5.  Select **Clone**.

            The calibration attribute is cloned to the selected enterprise asset.

    -   To clone a calibration attribute from another enterprise asset to this enterprise asset, use the following steps:
        1.  Select **Clone from**.

        2.  In the Select attribute to clone dialog box, select the **Clone as active** check box to automatically set the cloned calibration attribute to active.
        3.  Select the check box for the calibration attribute that you want to clone.
        4.  Select **Clone**.

            The calibration attribute is cloned to the enterprise asset and appears in the list of available calibration attributes.


**Parent Topic:**[Create and manage enterprise assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/enterprise-asset-management/create-manage-enterprise-assets.md)

