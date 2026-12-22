---
title: Configuring Entity Based Access
description: Configure the Entity Based Access application by installing it from the ServiceNow Store and by setting up Entity Based Access properties in the instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-common-functions/setting-up-entity-based-access.html
release: brazil
product: GRC Common Functions
classification: grc-common-functions
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Entity Based Access, Common GRC features, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Configuring Entity Based Access

Configure the Entity Based Access application by installing it from the ServiceNow Store and by setting up Entity Based Access properties in the instance.

## Setting up entity-based access

Entity-based access limits which GRC records a user can read, based on the entities those records are linked to. A risk manager responsible for Asia operations, for example, sees only the records linked to Asia entities.

Setting it up has two parts. First, you configure who can access records linked to a chosen entity, entity class, or entity type. Then you apply that restriction to records:

-   in bulk for records that already exist
-   through record access rules for records created later

Configuring entity access alone does not restrict any records.

The following diagram shows the setup flow, from installing the plugin to records carrying the `eba_restriction` field set to true.

\[Omitted image "eba-setup-flow.png"\] Alt text: Flowchart showing the setup flow for entity-based access, from installing the plugin to records carrying the eba\_restriction field set to true.

## How user access is enforced on restricted records

Once records carry `eba_restriction = true`, entity-based access controls who can read them. Each read request passes through a series of checks. The following diagram shows the order of these checks. It applies only to records where `eba_restriction = true`. Records where the field is false are not restricted by entity-based access and follow standard role-based access.\[Omitted image "eba-user-enforcement.png"\] Alt text: Flowchart showing the order of access checks applied to records where eba\_restriction = true: the user's role, confidentiality, exclusion roles, and entity or record-level grants.

-   Entity-based access works alongside standard role-based ACLs. A user must first have the GRC role required to read the table. On records where `eba_restriction = true`, an additional read ACL then checks whether the user has access to the record's entity. Records where `eba_restriction = false` skip that second check.
-   If the record is confidential, only the users and groups on its confidential allowed list can read it. Confidentiality overrides all entity-based access grants, including exclusion roles.
-   Users with an exclusion role bypass entity-based access entirely and can read the record. No further check is performed.
-   If the user opened a record, is referenced in an active entity configuration or a record access rule, the user has access to the record.

-   **[Install the Entity Based Access application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/install-entity-based-access.md)**  
Install the GRC: Entity Based Access \(sn\_grc\_ent\_access\) application.
-   **[Set up Entity Based Access properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/set-up-entity-based-access-properties.md)**  
Enable or disable the Entity Based Access properties to control access to the objects that are associated with an entity.

**Parent Topic:**[Entity Based Access](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/entity-based-access.md)

