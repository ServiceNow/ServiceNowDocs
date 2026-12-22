---
title: Create Entity Class form
description: To create an entity class, you must fill in the fields in the Details tab of the Create new entity class form. Refer to the field descriptions to accurately fill in the details.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-common-functions/create-entity-class-ws.html
release: brazil
product: GRC Common Functions
classification: grc-common-functions
topic_type: reference
last_updated: "2026-12-07"
reading_time_minutes: 2
breadcrumb: [Create, Entity classes, Entities, Common GRC features, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Create Entity Class form

To create an entity class, you must fill in the fields in the Details tab of the Create new entity class form. Refer to the field descriptions to accurately fill in the details.

<table id="table_FloorForm"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Structure

</td><td>

Structure of the entity class. The options are as follows:-   **Single**: Option to configure a single dimension entity class.
-   **Composite**: Option to configure a multidimensional entity class.

**Note:** The Composite Entity Management application must be installed to configure a composite entity class.

</td></tr><tr><td>

Number of dimensions

</td><td>

Option to select the required number of entity class dimensions. This field appears only when **Composite** is selected from **Structure**.**Note:** You can select up to 5 dimensions.

</td></tr><tr><td>

Applicable entity classes

</td><td>

Option to select the required entity classes. The order in which you select them doesn’t affect the risk roll-up, but the same order will be used to choose entities from each class. This field appears only when **Composite** is selected from **Structure**.

</td></tr><tr><td>

Name

</td><td>

Name of the entity class.**Note:** If you select **Composite** in the **Structure** field, the name is automatically generated based on the selected entity classes, with a separator between them.

</td></tr><tr><td>

Description

</td><td>

Additional information about the entity class.

</td></tr><tr><td>

Parent class

</td><td>

Parent class associated with the new entity class such as Company or Department. This field appears only when **Single** is selected from **Structure**.

</td></tr><tr><td>

Is root

</td><td>

Condition to check if the new entity class is a root. Options are **True** or **False**. This field appears only when **Single** is selected from **Structure**.

</td></tr><tr><td>

Primary risk assessment methodology

</td><td>

Risk assessment methodology that must be used as the primary methodology for the entity class. This field is displayed only when the Risk Management application is installed.

</td></tr><tr><td>

Tier

</td><td>

Tier for the new entity class such as Application or Business. For more information, see [Entity tiers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/entity-tier-in-risk-ws.md). This field appears only when **Single** is selected from **Structure**.

</td></tr><tr><td>

Functional domain

</td><td>

Functional domain tag that determines the workspaces where the entity class and its related records are displayed. For example, if you add the `Privacy` tag, the Privacy Workspace displays this entity class. This field is in the **Settings** section.

</td></tr><tr><td>

Attachments

</td><td>

Attachments associated with the entity class that is displayed in the side panel.

</td></tr></tbody>
</table>**Parent Topic:**[Create an entity class](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/create-new-entity-class-ws.md)

