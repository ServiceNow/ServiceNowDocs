---
title: Indicators used in the CMDB success advisor for HAM dashboard
description: Indicators enable viewing of high-level metrics that highlight data quality, completeness, and synchronization issues across hardware assets and configuration items \(CIs\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/hardware-asset-management/cmdb-sa-ham-dashboard-indicators.html
release: brazil
product: Hardware Asset Management
classification: hardware-asset-management
topic_type: reference
last_updated: "2026-11-10"
reading_time_minutes: 4
keywords: [HAM advisor dashboard indicators, hardware CI normalization status, assets missing CI, CI install status vs asset state mismatch, hardware asset data quality indicators]
breadcrumb: [Use HAM advisor, Use, Hardware Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Indicators used in the CMDB success advisor for HAM dashboard

Indicators enable viewing of high-level metrics that highlight data quality, completeness, and synchronization issues across hardware assets and configuration items \(CIs\).

## CIs included in the indicator counts

Every indicator except Assets missing CI and Assets created for virtual CIs counts a CI only when both of the following conditions are true:

-   The **Operational status** field of the CI is set to Operational.
-   The class of the CI matches a model category in the dashboard scope, and the **Asset class** field of that model category is set to Hardware \[alm\_hardware\].

The conditions in the entry for an indicator apply in addition to these two conditions.

## CMDB success advisor for HAM dashboard indicators

-   **Assets created for virtual CIs**

    Total number of CI records from the Computer \[cmdb\_ci\_computer\] class where the **Is Virtual** field is true and the **Asset** field is not empty, measured daily. The class of the CI matches the CI class of a model category in the dashboard scope.

-   **Assets missing CI**

    Total number of hardware assets from the Hardware \[alm\_hardware\] table with the **State** field set to In use and the **Configuration Item** field empty, measured daily. The model category of the asset is in the dashboard scope.

-   **CIs by normalization status**

    Total number of CI records from the Hardware \[cmdb\_ci\_hardware\] class, measured daily and grouped by model category and HAM normalization status, based on the Normalized status field on the associated hardware product model.

-   **CI install status vs. asset state matched**

    All CI records from the Hardware \[cmdb\_ci\_hardware\] class where the installation status correctly aligns with the expected asset state, promoting accurate and reliable asset management.

-   **CI install status vs. asset state mismatched**

    All CI records from the Hardware \[cmdb\_ci\_hardware\] class with an installation status that doesn’t align with the expected asset state, resulting in erroneous asset management.

-   **CI lifecycle stage vs. asset lifecycle stage matched**

    All CI records from the Hardware \[cmdb\_ci\_hardware\] class with a life cycle stage matched between the CI and its linked asset. This indicator is supported only on instances where the CSDM Activation plugin \(com.snc.cmdb.csdm.activation\) is installed and migrated to life cycle stage.

-   **CI lifecycle stage vs. asset lifecycle stage mismatched**

    All CI records from the Hardware \[cmdb\_ci\_hardware\] class with a life cycle stage mismatch between the CI and its linked asset. This indicator is supported only on instances where the CSDM Activation plugin \(com.snc.cmdb.csdm.activation\) is installed and migrated to life cycle stage.

-   **CIs missing asset**

    Total number of CI records from the Hardware \[cmdb\_ci\_hardware\] class missing a linked asset, measured daily, where the Asset field of the CI is empty.

-   **CIs missing assigned to**

    Total number of CI records from the Hardware \[cmdb\_ci\_hardware\] class missing an assigned owner, measured daily, where the CI lacks an assigned owner.

-   **CIs missing location**

    Total number of CI records from the Hardware \[cmdb\_ci\_hardware\] class missing a location, measured daily, where the CI doesn’t have a location assigned.

-   **CIs missing managed by group**

    Total number of CI records from the Hardware \[cmdb\_ci\_hardware\] class missing a managed by group, measured daily, where the CI doesn’t have a managed by group assigned.

-   **CIs missing manufacturer**

    Total number of CI records from the Hardware \[cmdb\_ci\_hardware\] class missing a manufacturer, measured daily, where the CI doesn’t have a manufacturer specified.

-   **CIs missing model ID**

    Total number of CI records from the Hardware \[cmdb\_ci\_hardware\] class missing a model ID, measured daily, where the CI doesn’t have a model ID or model display name specified.A CI is also counted when its model is named Unknown. The list opened from the CIs missing model ID card uses the same conditions.

-   **CIs missing model name**

    Total number of CI records from the Hardware \[cmdb\_ci\_hardware\] class missing a model name, measured daily, where the CI doesn’t have a model name specified, with or without a model ID.A CI is also counted when its model is named Unknown. The list opened from the CIs missing model name card uses the same conditions.

-   **CIs missing model number**

    Total number of CI records from the Hardware \[cmdb\_ci\_hardware\] class missing a model number, measured daily, where the CI is not associated with a model ID, or is associated with a model ID that is missing a model number.

-   **CIs missing serial number**

    Total number of CI records from the Hardware \[cmdb\_ci\_hardware\] class missing a serial number, measured daily, where the CI doesn’t have a serial number assigned.

-   **CIs not updated in last 7 days**

    Total number of CI records from the Hardware \[cmdb\_ci\_hardware\] class not updated in the last seven days, measured daily, where the update timestamp is older than seven days.

-   **CIs not updated in last 14 days**

    Total number of CI records from the Hardware \[cmdb\_ci\_hardware\] class not updated in the last 14 days, measured daily, where the update timestamp is older than 14 days.

-   **CIs not updated in last 30 days**

    Total number of CI records from the Hardware \[cmdb\_ci\_hardware\] class not updated in the last 30 days, measured daily, where the update timestamp is older than 30 days.

-   **CIs not updated in last 60 days**

    Total number of CI records from the Hardware \[cmdb\_ci\_hardware\] class not updated in the last 60 days, measured daily, where the update timestamp is older than 60 days.

-   **CIs not updated in last 90 days**

    Total number of CI records from the Hardware \[cmdb\_ci\_hardware\] class not updated in the last 90 days, measured daily, where the update timestamp is older than 90 days.

-   **Duplicate CIs**

    Total number of CI records from the Hardware \[cmdb\_ci\_hardware\] class identified as duplicates, measured daily, based on the results of the HAM duplicate CI audit process.

-   **Hardware CIs group by**

    Total number of CI records from the Hardware \[cmdb\_ci\_hardware\] class, measured daily and grouped by model category and discovery source.


