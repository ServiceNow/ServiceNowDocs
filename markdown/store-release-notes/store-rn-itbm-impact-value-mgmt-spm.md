---
title: Impact Value Management - SPM release notes
description: Version history for the Impact Value Management - SPM application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-itbm-impact-value-mgmt-spm.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 1
breadcrumb: [ServiceNow Store - Strategic Portfolio Management version history release notes, ServiceNow Store version history release notes]
---

# Impact Value Management - SPM release notes

Version history for the Impact Value Management - SPM application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 5.0.3 - December 2026**
    -   This release modernizes the underlying architecture of the Data Collection app for Strategic Portfolio Management \(SPM\) to the ServiceNow Fluent framework, improving maintainability and long-term supportability.
    -   Compatible: Australia, Brazil
-   **Version 4.0.3 - October 2026**
    -   As part of this update, the SPM data collection apps are renamed toStrategic Portfolio Management aligned to Product Line. This change only affects how the apps are presented; the underlying data collection functionality itself remains unchanged.
    -   Compatible: Zurich, Australia, Brazil
-   **Version 3.1.0 - September 2026**

    Compatible: Zurich, Australia, Brazil

-   **Version 3.0.1 - December 2025**

    Compatible: Yokohama, Zurich

-   **Version 2.1.0 - February 2025**
    -   Fixed: Metrics involving active user counts \(or other queries that rely on a change of state\) are now excluded from historical data collection for periods exceeding one month. This change ensures data accuracy, as such metrics cannot be reliably captured using point-in-time queries.
    -   Compatible: Washington DC, Xanadu, Yokohama
-   **Version 2.0.0 - December 2024**
    -   The Impact Value Management Data Collection Dashboard for Strategic Portfolio Management \(SPM\) gives Impact customers an automated solution for gathering standard ServiceNow value metrics, enhancing their value journey.
    -   Sharing Metrics with ServiceNow ServiceNow's integration gathers value metrics from customer instances on a monthly basis. Please note that integration with ServiceNow's centralized Impact instance is not available for Regulated customers \(Standalone and SSP\) and may necessitate granting user access for instances using the ServiceNow SNC security plugin. The Data Collection Apps will remain functional even if the integration with ServiceNow is unavailable; however, Metrics Data will need to be transferred manually in such cases.

