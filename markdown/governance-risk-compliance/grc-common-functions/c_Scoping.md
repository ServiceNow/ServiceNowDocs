---
title: Entity scoping in GRC
description: Entity scoping is permitted in each of the core GRC applications. Scoping provides a way to allocate risks and controls at different levels. Dependencies are created using the dependency map in the GRC Workbench.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-common-functions/c\_Scoping.html
release: brazil
product: GRC Common Functions
classification: grc-common-functions
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Entities, Common GRC features, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Entity scoping in GRC

Entity scoping is permitted in each of the core GRC applications. Scoping provides a way to allocate risks and controls at different levels. Dependencies are created using the dependency map in the GRC Workbench.

## Entity scoping overview

**Note:** Starting with the New York release, the term profile was replaced with the term entity. See [Governance, Risk, and Compliance application nomenclature updates and industry terminology](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/grc-terms.md) for more information about all updated GRC application terms.

Organizations have various control owners maintaining individual files and spreadsheets for tracking the compliance of different systems, projects, organizations, etc. In this environment, risk managers cannot avoid or even be aware of the duplicate risks and controls created on shared entities. The entire purpose of entity scoping is to provide a top-down approach for maintaining your risk universe, which is the hierarchical library of both risks and controls. Mature organizations with a healthy risk posture find that most risks are standard and recurring. Entity scoping helps you catalog and visualize upstream and downstream risks and controls based on the roll up of the related entities.

\[Omitted image "entity-approach.png"\] Alt text: Legacy bottom-up approach to improved top-down system

1.  Create or edit **Entity Types** and map them using the **Entity Filter** to existing ServiceNow® tables.
2.  Map these entity types to external regulations and internal policies using control objectives and risk statements.
3.  Generate risk and control instances on related entities.
4.  Maintain your risk appetite and scoring results by the aggregated calculation for entities; all combos for risk scores on risk roll up.

\[Omitted image "scoping-process.png"\] Alt text: image shows scoping process with old and new terms

-   **[Generate risks and controls from entity types](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/t_CreateProfileTypes.md)**  
Create and edit entity types and map them to existing ServiceNow® tables for which you must track compliance \(applications, departments, regions, processes, systems, etc.\). Entities are assigned to control objectives and risk statements, which generate controls and risks for every entity type.
-   **[Create independent entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/create-a-profile.md)**  
Entities can be created manually, rather than generating them from the entity types. Entities can also be created without needing to refer to an existing ServiceNow® table, like assets, applications, business services, or processes.
-   **[Relate entities to each other](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/relate-profiles-to-each-other.md)**  
Create relationships between entities to understand how controls and risks affect each other and how they affect the enterprise.
-   **[Relate entities to form a hierarchy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/relate-entities-in-workspace.md)**  
Add upstream and downstream entities to an entity to show how the entities depend on each other and how they affect the enterprise.

**Parent Topic:**[Exploring the entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/exploring-the-entities.md)

