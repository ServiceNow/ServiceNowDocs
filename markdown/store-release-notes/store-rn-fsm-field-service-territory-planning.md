---
title: Field Service Territory Planning release notes
description: Version history for the ServiceNow Field Service Territory Planning application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-fsm-field-service-territory-planning.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 3
breadcrumb: [ServiceNow Store - Field Service Management version history release notes, ServiceNow Store version history release notes]
---

# Field Service Territory Planning release notes

Version history for the ServiceNow® Field Service Territory Planning application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 31.1.3 - December 2026**
    -   Changed:
        -   When territories are in use, the dispatch group on a work order task is now kept in line with the task's territory. A dispatch group that doesn't belong to the territory is cleared, and the dispatch group is filled in automatically when the territory has only one.
    -   Fixed:
        -   Agent relocation:
            -   Relocating an technician to a new location now saves the new start and end location the first time, so the technician's travel is planned appropriately.
            -   The new start and end location now applies to exactly the dates you entered.
            -   A technician can no longer end have more than one default start and end location.
            -   You can now relocate an technician again for the same dates.
            -   When a technician is marked inactive, draft tasks assigned to that technician are unassigned.
            -   Only the technicians's tasks on the relocation dates are unassigned. Previously, all of the technician's tasks in the territory were unassigned. This also applies when a technician is made inactive in a territory for certain dates.
            -   The Relocate Agent dialog now handles dates correctly for users who use a date format other than the system default.
        -   Territories and task assignment:
            -   Changing a task's assignment group, or dragging a task to a technician or crew, no longer changes the task's territory unexpectedly.
            -   Removing a group from a territory no longer removes the group's technicians from the territory.    - A rank is now always required for an assignment territory.
        -   Geographies:
            -   Composite geographies are shown on the map again when you create or edit them, andSave andCancel work again when you edit a geography.
            -   In the Add Geography and Edit Geography panels, the Associated Geographies section now shows the geographies you selected instead of empty placeholder rows. When none are selected, it shows a clear empty message without leftover loading bars, and the list lines up with the rest of the panel.
        -   Roles and access:
            -   Only territory managers can create territories.
            -   Territory planners can manage crews again.
        -   Translation: Agent and crew counts on the territory map and territory details are now translated.
        -   Demo data: The Denver territory in the demo data now covers the Denver demo locations.
-   **Version 31.0.2 - October 2026**
    -   New: Contains internal code updates with no impact to existing functionality or user-facing behavior.
    -   Fixed:
        -   Territory selection in the console now correctly highlights the region on the map. The system uses the correct geography identifier, resolving issues caused by composite keys in map highlighting.
        -   Excessive lag during agent territory transfers has been resolved.
-   **Version 30.3.1 - August 2026**
    -   Fixed:
        -   Fixed an issue where selecting a territory in the Territory Planning console did not highlight the corresponding region on the map. The territory selections in the Territory Planning console now highlight the correct region on the map as expected.
        -   Territory-related map features \(drawing tools and visualization layers\) could previously stop working with Google updates to its Maps API. The integration uses a stable, tested map version when territory features are enabled, reducing the risk of these features breaking unexpectedly after a Google Maps update.
-   **Version 30.2.4 - June 2026**

    New: Updated Territory planning console accessibility

-   **Version 30.0.3 - March 2026**
    -   Field Service Territory Planning allows organizations to create and manage territories and the work within the territories. Territories are built around geographies and resources allowing the organizations to allocate the work and technicians effectively.
    -   Territories can be updated to match the resource availability or demand . The plugin also evaluates defined conditions to match each work order task to the most appropriate territory and the best-positioned technician or crew to handle it.

**Parent Topic:**[ServiceNow Store - Field Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-fsm-highlight.md)

