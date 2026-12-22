---
title: Using Investigative Case Management Entity Management
description: Investigators can use the Investigative Case Management Entity Management feature to manage all entities \(persons, locations, vehicles, property, firearms, organizations\) related to a case.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-explore-icm-entity-management.html
release: brazil
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 4
breadcrumb: [Investigative Case Management, Solutions, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Using Investigative Case Management Entity Management

Investigators can use the Investigative Case Management Entity Management feature to manage all entities \(persons, locations, vehicles, property, firearms, organizations\) related to a case.

Use a centralized Investigative Entity Management system with m@ster indexes for to reduce duplication and improve cross-case visibility. It enables creation and management of incident and investigation event timelines, role assignments, and entity linking within case workspaces. Key features include dedicated management tabs, data models for entities and relationships, audit tracking, and retention policies. This enhances investigative insights, data integrity, and collaboration while supporting AI efforts for smart import and case creation.

Investigators can view all individuals, entities, and locations connected to a case or recurring across cases. This improves investigative insights, reduces data entry duplication, and ensures that critical connections—like repeat offenders or high-risk addresses—aren't missed. Analysts and supervisors benefit from improved data integrity, faster case development, and more informed decision-making.

With the Entity Management feature, investigators can:

-   Create and view common master indices for Persons, Locations, Organizations, Vehicles, Property associated with the case through dedicated entity tabs. This can help reduce duplicates for all entities \(“John Smith” and “Johnny Smith” might be the same person\).
-   Associate multiple entities to each other and to the case
-   Create and manage a centralized Firearms master index to unify firearm records across investigations, storing critical identifiers, traits, and historical data in a dedicated Firearms tab and allowing firearms to be linked to related entities \(persons, events, cases, evidence, organizations, locations, property\) within the case
-   Create incident and investigation event records to help capture the timeline for important events that happen during the investigation, and the timeline of the investigation itself
-   View audit logs for all firearm record changes and relationship updates
-   Associate multiple entities to each other and to the case, and manage all entities and their relationships to the case
-   Render all entities, evidence, tasks, and related cases as an interactive knowledge graph; set any node as the home node to re-map relationships, then export to PDF/PPT.
-   Auto-create an immutable, time-stamped snapshot of a shared entity at case association, and provide insights into how many active cases an edit will affect — with a full who/when/what audit trail.
-   Quickly configure case access by office and/or assignment group.

## Entities in Investigative Case Management

Investigators can access Entity Management directly from the Investigative Case Management workspace through any of the seven dedicated Entity tabs.

The following entity types are included with Investigative Case Management by default, and investigators can add as many as necessary to the case through the ICM workspace.

-   Persons
-   Locations
-   Events
-   Vehicles
-   Property
-   Organization
-   Firearm

ICM supports management of persons, property, vehicles, organizations, locations, and events. Specialized entity types like firearms include detailed identification, specifications, origin, and ballistic information, all linkable to cases and to each other.

## Entity Tabs

Investigators and supervisors will mainly interact with case entities through the dedicated entity tabs in the workspace. Each tab allows the user to create as many records as needed, and add related cases and associate other entities.

\[Omitted image "psds-icm-entities-tabs-highlight.png"\] Alt text: Entity tabs in Entity Management

-   **Persons**

    The Person tab allows users to create and manage person records. Users can add new Persons, view existing ones in a related tab or list, and edit records. Users can add different person types to a case using the categories provided. Users are also able to link/delete other associated entities to a person, and view associated entities.

    \[Omitted image "psds-icm-persons-tab-entity.png"\] Alt text: entity persons view

-   **Vehicles**

    The Vehicles tab allows users to create and manage vehicle records. Users can add new vehicles, view existing ones in a related tab or list, and edit them. It also supports linking to other entities for context and traceability. The vehicle index and firearm index tables are an extension of the property index table.

-   **Locations**

    The Locations tab allows users to store critical information about case locations and their relationship to the case.

-   **Events**

    The Events tab allows users to create incident and investigation event records. These records help capture the timeline for important events that happen during the investigation.

-   **Property**

    The Property tab allows users to create and manage property records. Users can add new properties, view existing ones in a related tab or list, and edit them. It also supports linking to other entities for context and traceability.

-   **Organizations**

    The Organization tab allows users to create and manage records of organizations that are related to the case. Users can add new organizations, view existing ones in a related tab or list, and edit details as they are available. It also supports linking to other entities for context and traceability.

-   **Firearm**

    The Firearm tab allows users to create and manage firearm records. Users can create and manage firearms and manually related entities. Each firearm profile stores critical identifiers, traits, and historical data. Users can add new firearms, view existing ones in a related tab or list, and edit them. The vehicle index and firearm index tables are an extension of the property index table.

    \[Omitted image "psds-icm-firearms-tab-entity.png"\] Alt text: entity firearms view


## Entity Completeness

In the Entity Management form, not every field is mandatory. The form captures as much information as possible, without imposing strict restrictions on the information that can be added. However, each entity record contains a completeness field that tracks whether the record has sufficient data to be searchable within ICM.

An entity is only returned in search results when its completeness field is set to true. Completeness is recalculated automatically whenever relevant fields are updated, ensuring search visibility reflects the current state of the record. To see completeness rules for each entity type, see [Completeness Rules by Entity Type](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-icm-ref-entity-man-completeness-rules.md).

