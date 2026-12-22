---
title: Workplace Space Management
description: Workplace Space Management is the set of applications and modules that you use to view, administer, plan, and allocate spaces in Workplace Service Delivery.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/workplace-space-management/space-mgmt-overview.html
release: brazil
product: Workplace Space Management
classification: workplace-space-management
topic_type: concept
last_updated: "2026-12-22"
reading_time_minutes: 5
breadcrumb: [Explore, Workplace Space Management, Workplace Service Delivery, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Workplace Space Management

Workplace Space Management is the set of applications and modules that you use to view, administer, plan, and allocate spaces in Workplace Service Delivery.

Workplace Space Management \(`sn_wsd_spcmgmt`\) provides access to space planning features.

**Note:** The Workplace Core plugin \(`sn_wsd_core`\) must be installed first before installing Workplace Space Management.\[Omitted image "spaces-flow-space-mgmt-to-workplace-central.png"\] Alt text: Create and configure spaces. Allocate, assign and optimize spaces.

## Space administration and location data

Space Administration is the application that lets you view and manage spaces and the rest of the location hierarchy: spaces, areas, floors, buildings, campuses, sites, and regions. Most organizations populate these records through foundational data integrations or CAD files rather than entering them manually.

The Workplace Service Delivery location tables extend the global `cmn_location` table. They aren't separate copies. The **Class** value on a location record determines which Workplace Service Delivery table displays it, and the record keeps its original sys\_id and relationships. If your organization is using floor maps, a parallel set of location tables must be kept in sync with the Workplace Service Delivery tables.

|cmn\_location Class|Workplace Service Delivery table|Synchronized Indoor Mapping table \(applicable only if floor maps are used\)|
|-------------------|--------------------------------|----------------------------------------------------------------------------|
|Space|`sn_wsd_core_space`|Place \(`sn_map_core_place`\)|
|Floor|`sn_wsd_core_floor`|`sn_map_core_floor`|
|Building|`sn_wsd_core_building`|`sn_map_core_building`|
|Campus|`sn_wsd_core_campus`|`sn_map_core_campus` \(the only Indoor Mapping table shown by default in the application navigator\)|
|Site|`sn_wsd_core_site`|Not applicable|
|Region|`sn_wsd_core_region`|Not applicable|

A Workplace Service Delivery location record and its `cmn_location` parent are a single record. An Indoor Mapping record is separate and is linked to the Workplace Service Delivery record through an `indoor_map_[location type]` field, so the two sets of records must be kept in sync. Indoor Mapping is required for using a floor map for a selected location.

**Note:** The Space table has a **Space type** field that includes a Room option. You can store room data in the Space table and no longer need a separate Room table.

## Structures for allocating space

-   Neighborhoods: Groups of spaces assigned to a set of employees, such as a department or business unit. A neighborhood can span multiple campuses, buildings, and floors.
-   Workplace entities: Custom organizational hierarchy levels, such as business units or divisions, to which you can associate spaces and neighborhoods. They extend the earlier options of allocating by department or cost center.
-   Space ownership and tenancy: Usage allocations on individual space records for entities, departments, or cost centers. They represent shared or co-owned spaces more precisely.

## Space planning and space optimization

Space planning covers the activities that space planners perform to view, manage, and optimize the spaces an organization uses. Space optimization is the part of planning that reviews how space is allocated, so that usage is efficient and waste is minimal. Space planners do most of this work in the Workplace Central workspace.

## How Workplace Central supports space optimization and allocation

Workplace Central \(`sn_wsd_central`\) gives space planners a single visual workspace for managing allocations and optimizing space.

-   Centralizes space insights. The Workplace Analytics tab brings together dashboards for space optimization, lease administration, maintenance, occupancy, reservations, cases, visitors, and synchronization health.
-   Automates occupancy data. Workplace Connectors integrate with badging vendors, so the Occupancy dashboard requires less manual input.
-   Updates allocations visually. Map-based space administration lets planners edit space attributes and allocation data, individually or in bulk, from interactive floor plans. Changes update production data immediately, and the data can be exported.
-   Tests changes safely. Scenario planning creates a copy of a building, including its floors, spaces, and user assignments. Planners can try allocation changes in stack or floor plan views without affecting the published building.
-   Provides multiple views of allocation. Planners can view allocations by department, cost center, neighborhood, space type, assignment type, or space status.
-   Supports review and deployment. Planners can publish scenarios for other planners to review, then deploy the approved scenario.
-   Turns scenarios into action. The **Move Management** tab generates bulk move requests from a deployed scenario and groups related moves into projects in the Move Scheduler. It also tracks move cases and tasks, including employee-initiated requests.
-   Fulfills employee space requests. Move requests that come from the Space Recommender or from desk change requests are processed on the **Move Management** tab, alongside the bulk moves generated from scenarios.
-   Optimizes reservations. The **Event Planner** tab shows reservations in a schedule view, where planners can change times or locations, or drag reservations on behalf of employees.

**Note:** Floor plan-based scenario planning requires Indoor Mapping floor plans, and the **Space Planning** view must be configured for each campus in Map Studio. Without configured maps, planners can view stack plans at the building level only.

## Employee-initiated moves and the Space Recommender

Employees can request individual moves from Employee Center, for example with the **Request a desk change** catalog item. These requests change permanent or flex seat assignments. They aren't reservations.

Employees who don't know which spaces are available can submit the **Space assist request** catalog item. It returns up to three recommended spaces, based on the employee's criteria and on rules that the workplace administrator defines.

**Important:** Before employees can use this request, the workplace administrator must set the `sn_wsd_core.ALLOCATION_TYPE` property to `cost_center`, `department`, or `workplace_entity`.

After the request is submitted, the employee opens the case in Employee Center and finds the recommendations on the **Tasks/To-dos** tab. Each option shows the percentage of criteria it matches and can be previewed on a map. The employee selects one of the options or none of them. A selection generates a move request, which the Workplace Management team processes on the **Move Management** tab in Workplace Central.

## Required plugins

Space Management features depend on the following plugins:

-   Workplace Core \(`sn_wsd_core`\)
-   Workplace Space Management \(`sn_wsd_spcmgmt`\)
-   Workplace Central \(`sn_wsd_central`\)
-   Workplace Indoor Mapping \(`sn_wsd_indoor_map`\)
-   Workplace Move Management \(`sn_wsd_move`\)
-   Workplace Case Management \(`sn_wsd_case`\)

**Parent Topic:**[Exploring Workplace Space Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-space-management/explore_wsm.md)

**Related topics**  


[Space Optimization]()

[Scenario planning]()

[Schedule Planning]()

