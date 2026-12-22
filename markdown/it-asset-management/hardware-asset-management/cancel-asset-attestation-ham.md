---
title: Cancel an asset attestation
description: Cancel an asset attestation when you no longer have to validate the ownership of the serialized assets.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/hardware-asset-management/cancel-asset-attestation-ham.html
release: brazil
product: Hardware Asset Management
classification: hardware-asset-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Audit your hardware assets by using Asset Attestation, Attestation and conformance, Use, Hardware Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Cancel an asset attestation

Cancel an asset attestation when you no longer have to validate the ownership of the serialized assets.

## Before you begin

Role required: asset or inventory\_admin

## About this task

An asset attestation that's in the In progress state can only be canceled.

## Procedure

1.  Navigate to **Workspaces** &gt; **Hardware Asset Workspace** &gt; **Asset operations**.

2.  From the **Attestation** list, select **Attestations**.

    The list of all asset attestations that are in the In progress, Closed complete, or Canceled state is displayed.

3.  Select an attestation record that's in the In progress state.

4.  Select **Cancel attestation**.

5.  In the Confirmation dialog box, select **Yes**.


## Result

-   The state of the asset attestation changes to Canceled.
-   The status of the assets in the asset attestation that aren't confirmed by the employees' changes from Open to Canceled.

**Parent Topic:**[Audit your hardware assets by using Asset Attestation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/audit-hardware-assets-attestation.md)

