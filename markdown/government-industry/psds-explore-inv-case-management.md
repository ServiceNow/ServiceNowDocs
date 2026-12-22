---
title: Exploring Investigative Case Management
description: The Public Sector Investigative Case Management \(ICM\) solutions workspace provides a single location for investigators to organize assets related to an investigation. Investigators and supervisors can use ICM to initiate and manage investigative cases, view the full context of an investigation, and get relevant recommendations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-explore-inv-case-management.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 5
breadcrumb: [Playbooks and Solutions, Explore, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Exploring Investigative Case Management

The Public Sector Investigative Case Management \(ICM\) solutions workspace provides a single location for investigators to organize assets related to an investigation. Investigators and supervisors can use ICM to initiate and manage investigative cases, view the full context of an investigation, and get relevant recommendations.

\[Omitted image "psds\_icm\_landing\_page.png"\] Alt text: ICM Landing page agent view

Investigative Case Management is a process solution for government investigative agencies to organize, track, and resolve investigations at all levels of government, across multiple case types. Whether the case involves fraud, organized crime, public safety incidents, or regulatory violations, investigative agencies can use ICM a structured way to manage leads, manage evidence, coordinate across roles, and see an investigation through. Investigative Case Management helps provide investigators with the structure they need to revisit facts, make connections across cases, and manage a web of people, organizations, vehicles, and physical evidence simultaneously. Agencies can use ICM for multiple investigation case types, such as:

-   Fraud, waste, and abuse
-   Corruption and misconduct
-   Public safety investigations
-   Regulatory and compliance violations
-   Supply chain resource diversion
-   Child Welfare

Designed for government investigative agencies at the federal, state, and local level, Investigative Case Management aims to provide a complex data ecosystem that allows centralized visibility across every case, entity, and piece of evidence on a single platform.

## Key Features

Key features of Investigative Case Management include:

-   **Entity Management**

    The Investigative Entity Management feature provides investigative agencies with a structured system that enables the creation and management of master indexes for persons, locations, organizations, vehicles, and property associated with an investigation, as well as a dedicated firearm master index. It enables creation and management of incident and investigation event timelines, role assignments, and entity linking within case workspaces.

    \[Omitted image "psds-entity-management-firearms-view.png"\] Alt text: Investigative Case Management Entity Management Firearms view

    With Entity Management, investigators can:

    -   Create common master indices for Persons, Locations, Organizations, Vehicles, Property associated with the case.
    -   Create and manage a centralized Firearms master index to unify firearm records across investigations, storing critical identifiers, traits, and historical data in a dedicated Firearms tab and allowing firearms to be linked to related entities \(persons, events, cases, evidence, organizations, locations, property\) within the case.
    -   Create incident and investigation event records to help capture the timeline for important events that happen during the investigation, and the timeline of the investigation itself.
    -   View audit logs for all firearm record changes and relationship updates.
    -   Associate multiple entities to each other and to the case, as well as manage all entities and their relationships to the case.
    -   Visualizes entities, evidence, tasks, and related cases as an interactive knowledge graph, surfacing hidden connections and blind spots with Case Link Analysis.
    -   Create a work order directly from an investigative task, so field dispatch happens inside the ICM workspace.
    For more information on Entity Management, see [Using Entity Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-explore-icm-entity-management.md).

-   **Evidence Management**

    The ICM Investigative Evidence Management feature users to upload or log evidence—such as documents, images, or physical items— and and map them to the relevant investigations, subjects, events, locations, vehicles, organizations, and properties, capturing key metadata like type, source, date received, notes, and optional custody tracking. With Evidence Management, investigators have a single, centralized interface for viewing and managing all evidence associated with a case, regardless of where it is physically stored, ensuring evidence can be consistently classified, accessed, and associated with relevant investigative records.

    \[Omitted image "psds-evid-management-coc-view.png"\] Alt text: Investigative Case Management Evidence Management Chain of Custody Log View

    With Entity Management, investigators can:

    -   Create evidence record objects to track and link evidence to investigations.
    -   Link to external evidence storage solutions via a configurable URL field.
    -   Introduce a digital chain of custody feature that tracks the movement, transfer, and status changes of evidence records with timestamps and responsible personnel for each action.
    -   Enable relationship mapping between pieces of evidence and all relevant case entities \(People, Locations, Vehicles, Events, Property, and Organizations\).
    For more information on Evidence Management, see [Using Evidence Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-explore-icm-evidence-management.md).

-   **Master Index Versioning**

    Adds immutable, time-stamped entity snapshots and cross-case impact warnings so investigators can update shared entities without contaminating parallel cases. When an entity is linked to a case, the system locks an immutable, time-stamped snapshot of exactly what that entity looked like — defensible proof of “what we knew when” for prosecution and appeals. Before an update, investigators are told upfront how many active cases will be affected and can proceed globally or create a case-specific version. Every change is captured in a complete who/when/what audit trail, delivering OIG audit-readiness and chain-of-custody protection.

-   **Case summarization and Narrative refinement gen-AI skills**

    \[Omitted image "psds-icm-case-summary.jpg"\] Alt text: Investigative Case Management genai case summary view

    Synthesize case narratives, entities, evidence, and activity into a condensed, structured summary using the ServiceNow Otto for Public Sector Digital Services \(PSDS\) Investigative Case summarization skill, allowing agents to grasp case context, respond to inquiries, propose solutions, and integrate generated resolution information for investigative outcomes into the case record. This skill integrates into the ICM workspace, allowing agents to generate a summary directly from the case record page.

    Refine the case narrative before supervisory review using the ICM Narrative refinement AI skill. This skill, accessible through the ServiceNow Otto for Public Sector Digital Services \(PSDS\) context menu directly on the case record page, integrates into the ICM workspace.


## Key Personas

Key personas of Investigative Case Management include:

-   the Investigator, who leads or participates in the investigation from initiation to resolution, and has a team of experts &amp; leadership.
-   a Witness, who wants to be able to report a potential crime to an investigative agency. An investigator can create a case from a witness complaint.
-   an Attorney, who prepare cases for court and advises on legal compliance and case strategy. An investigator can create a case based on information received from an Attorney's office.

For more information on the personas and roles involved in Investigative Case Management, see [Investigative Case Management Personas](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-data-model-icm-personas.md).

