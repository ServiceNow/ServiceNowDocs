---
title: Create New Legal entity form
description: On the Create New Legal entity form, fill in the fields to set up the digital resilience information.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/third-party-risk-management/tprm-create-new-legal-entity.html
release: brazil
product: Third-party Risk Management
classification: third-party-risk-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Create a legal entity and enhance digital resilience data, Use digital resilience third-party registers, Third-party Risk Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Create New Legal entity form

On the Create New Legal entity form, fill in the fields to set up the digital resilience information.

## Create New Legal entity form

<table id="table_omg_5d5_ddd"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td class="sub-head" colspan="2">

Digital resilience information

</td></tr><tr><td>

LEI of the entity

</td><td>

Legal Entity Identifier. A unique global identifier for the entity reported in the register of information. It uses the 20-character, alpha-numeric code based on the ISO 17442 standard.**Note:** When you enter or update this field, the system validates the code against the GLEIF database and auto-populates the Name of the entity and Country of the entity fields. If you then edit those fields to values that no longer match GLEIF data, an inline warning is displayed on the edited field. For more information, see [Validate Legal Entity Identifier codes for DORA reporting](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/third-party-risk-management/tprm-valid-lei.md).

</td></tr><tr><td>

Name of the entity

</td><td>

Legal name of the entity that maintains and updates the register of information.

</td></tr><tr><td>

Country of the entity

</td><td>

Two-letter country code where the license or the registration of the entity, as listed in the information register, was issued.

</td></tr><tr><td>

Type of entity

</td><td>

Types of the entity. Identify the type of the entity by using one of the following options:-   **Credit institutions**
-   **Investment firms**
-   **Central counterparties \(CCPs\)**
-   **Asset management companies**
-   **Account information service providers**
-   **Electronic money institutions**
-   **Crypto-asset service providers**
-   **Central security depository**
-   **Trading venues**
-   **Trade repositories**
-   **Payment institution**
-   **Other financial entity**
-   **Securitization repository**
-   **Crowdfunding service providers**
-   **Administrator of critical benchmarks**
-   **Credit rating agency**
-   **Institutions for occupational retirement provision**
-   **Insurance intermediaries, reinsurance intermediaries and ancillary insurance intermediaries**
-   **Insurance and reinsurance undertakings**
-   **Data reporting service providers**
-   **Managers of alternative investment funds**
-   **Non-financial entity: Other than ICT intra-group service provider**
-   **Non-financial entity: ICT intra-group service provider**
-   **Issuers of asset-referenced tokens**

</td></tr><tr><td>

Hierarchy of the entity within the group

</td><td>

Hierarchy of the entity within the group that is identified by using one of the following options:-   **Ultimate parent**
-   **Parent other than ultimate parent**
-   **Subsidiary**
-   **Entities other than entities of the group**
-   **Outsourcing**

</td></tr><tr><td>

LEI of the direct parent undertaking of the entity

</td><td>

Legal Entity Identifier \(LEI\) of the direct parent undertaking of the entity reported in the register of information. This field is displayed when the **Hierarchy of the entity within the group** field has one of the following values:-   **Parent other than ultimate parent**
-   **Subsidiary**
-   **Entities other than entities of the group**
-   **Outsourcing**

</td></tr><tr><td>

Date of last update

</td><td>

Date of last update made in the register of information in relation to the entity in the YYYY-MM-DD format.

</td></tr><tr><td>

Date of integration in the register of information

</td><td>

Date on which the entity was included in the register of information in the YYYY-MM-DD format.

</td></tr><tr><td>

Has the financial entity been deleted in the information register?

</td><td>

Information of the legal entity such as whether the financial entity been deleted in the information register. Available options are:

-   **Yes**: Displays the **Date of deletion in the register of information** field.
-   **No**: If the financial entity has been deleted in the information register, the date is auto-filled in the following field: **Date of deletion in the register of information**.

</td></tr><tr><td>

Currency

</td><td>

Code of currency used in preparing the financial entity's financial statements.

</td></tr><tr><td>

Value of total assets - of the financial entity

</td><td>

Monetary value of the total assets of the entity using the ICT services, as per the previous year's financial statement.

</td></tr></tbody>
</table>