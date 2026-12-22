---
title: Sample use cases
description: These scenarios show how to give three users access to different parts of the same organizational hierarchy by using the Entity Based Access application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-common-functions/sample-usecases.html
release: brazil
product: GRC Common Functions
classification: grc-common-functions
topic_type: concept
last_updated: "2026-11-26"
reading_time_minutes: 4
breadcrumb: [Entity Based Access, Common GRC features, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Sample use cases

These scenarios show how to give three users access to different parts of the same organizational hierarchy by using the Entity Based Access application.

## Use case scenario overview

ExampleCo is a multinational organization with operations that span the American and Asian continents. The company specializes in the insurance and banking industries. The following example shows the organizational hierarchy of this company.

\[Omitted image "eba-sample-hierarchy.png"\] Alt text: Organizational hierarchy of ExampleCo with the banking entities in both regions shown in blue and all other entities shown in green.

ExampleCo is the parent entity, and every other entity descends from it. ExampleCo America and ExampleCo Asia are its child entities, and each one owns the banking and insurance operations of its region. Each business unit then has its own product entities, such as loans and mortgages under America Banking, and credits and asset management in Asia Banking.

## Ways to grant access in this hierarchy

You can grant access in either of two ways:

-   By entity, which gives a user access to records of one entity and, if you choose, everything under it. For example, ExampleCo Asia is an entity, and users mapped to it get access to its records.
-   By entity class, which gives a user access to every entity that carries the class, regardless of region. For example, the Banking entity class is tied to Asia Banking and America Banking, and their respective child entities. A user mapped to this class gets access to the records of all these entities.

## Users in these scenarios

Three users need access to risk records, and each one is responsible for a different part of the hierarchy:

-   Shaun, Head of Asia Operations, needs the risk records of the banking and insurance businesses in Asia and of their product entities.
-   Beth, Operational Risk Manager for Banking, needs the risk records of the entire banking business across ExampleCo. That remit crosses both regions but excludes insurance.
-   Luke, Head of Banking Operations in Asia, needs the risk records of the banking business in Asia only.

An administrator creates each configuration and adds the users to it.

## Scenario 1: Access to all records in one region

Shaun heads Asia operations and needs the risk records of the entire Asia region, across both the banking and insurance business units. To grant this access, the administrator completes these steps:

-   Create an entity configuration for the ExampleCo Asia entity.
-   Set **Applicability** to **Selected entity and downstream entities** so that the access extends from Asia to all entities below it.
-   Add Shaun in the **Users** field, or add a group that Shaun belongs to in the **User groups** field.
-   Apply entity-based access restriction to new and existing risk records.

Shaun can now access the risk records of Asia and of all entities below it. The risk records of America and its businesses remain restricted.

## Scenario 2: Access to one business unit across regions

Beth heads operational risk for the entire ExampleCo banking business and needs the related risk records in both regions. To grant this access, the administrator completes these steps:

-   Create an entity class configuration for the Banking entity class.
-   Add Beth in the **Users** field, or add a group that Beth belongs to in the **User groups** field.
-   Apply entity-based access restriction to new and existing risk records.

Beth can now access the risk records of every entity that is tied to the Banking entity class, in both America and Asia. The risk records of the insurance business remain restricted.

## Scenario 3: Access to one business unit in one region

Luke heads banking operations for Asia and needs the risk records of the banking business in that region only. To grant this access, the administrator completes these steps:

-   Create an entity configuration for Asia Banking entity.
-   Set **Applicability** to **Selected entity and downstream entities** so that the access extends from Asia Banking to its child entities, Credits and Asset Management.
-   Add Luke in the **Users** field, or a add group that Luke belongs to in the **User groups** field.
-   Apply entity-based access restriction to new and existing risk records.

Luke can now access the risk records of Asia Banking and of its child entities. The risk records of America and of the insurance business remain restricted.

**Parent Topic:**[Entity Based Access](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/entity-based-access.md)

**Related topics**  


[Configure access to an entity's related records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/create-an-entity-access-configuration.md)

[Configure an entity class for a linked object](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/create-an-entity-class-configuration-for-entity-based-access.md)

[Set access restrictions using the entity based record access update utility](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/create-a-bulk-access-update-configuration.md)

[Configure entity-based record access rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/configure-continuous-eba-monitoring-on-record-types.md)

