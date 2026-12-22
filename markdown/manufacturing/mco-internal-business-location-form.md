---
title: Internal business location form
description: Internal Business Location \(IBL\) form to store information about an internal business location. This information includes the staff members assigned to that location, cases, sold products, and install base items created for customers.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/manufacturing/mco-internal-business-location-form.html
release: brazil
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Repair form, Reference, Manufacturing Commercial Operations]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Internal business location form

Internal Business Location \(IBL\) form to store information about an internal business location. This information includes the staff members assigned to that location, cases, sold products, and install base items created for customers.

<table id="table_fcx_rcl_bgc"><thead><tr><th>

Field

</th><th>

Definition

</th></tr></thead><tbody><tr><td>

Number

</td><td>

Automatically generated number of the internal business location. By default, the location numbers start with the prefix IBL.

</td></tr><tr><td>

Name

</td><td>

Name of the internal business location.

</td></tr><tr><td>

Type

</td><td>

Type of organization. Select any one of the following:-   Business location: Physical location of a business where a business operates
-   Business group: An organization that may also consist of a collection of parent and child companies operating as a single entity.

</td></tr><tr><td>

Business function

</td><td>

Type of functions offered at a business location. Select the following business function:-   Service: Select this type if a business location provides service-related functions, such as providing support, or resolving cases for accounts, consumers, or other business locations.
-   Sales: Select this type if a business location provides sales-related activities, such as creating or managing orders, generating quotes, handling opportunities or leads, managing pricing, offering product recommendations, or supporting account-based selling for accounts, consumers, or other business locations.
-   Service and Sales: Select both service and sales if the business location is providing both service-related and sales-related activities.

**Note:** You can create and manage orders and cases by selecting both types of business functions.


</td></tr><tr><td>

Manager

</td><td>

Manager of the internal business location.**Note:** Only internal users can be added as managers for the internal business locations.

</td></tr><tr><td>

Parent Internal Business Location

</td><td>

Parent of the business location. Use this field to create a parent-child hierarchy.

</td></tr><tr><td>

Street

</td><td>

Street address of the internal business location.

</td></tr><tr><td>

City

</td><td>

City where the internal business location is located.

</td></tr><tr><td>

State/Province

</td><td>

State or province where the internal business location is located.

</td></tr><tr><td>

ZIP/Postal code

</td><td>

ZIP code or postal code for the internal business location.

</td></tr><tr><td>

Customers served

</td><td>

Type of customers who are served at a business location. The customers served can be defined with two options:-   **All Customers**: Enables service organization staff to create and resolve issues for all the customers.
-   **Criteria-based**: Enables service organization staff to create and resolve issues only for customers associated with the service organization using certain criteria.

</td></tr><tr><td>

Website

</td><td>

Web address for the internal business location.

</td></tr><tr><td>

Email

</td><td>

Email ID used by the internal business location.

</td></tr><tr><td>

Phone

</td><td>

Phone number for the internal business location.

</td></tr><tr><td>

Open date

</td><td>

Date on which the business location becomes operational and available for customers.

</td></tr><tr><td>

Close date

</td><td>

Date on which the business location becomes non-operational and unavailable for customers.**Note:** The closed date must not be earlier than the open date.

</td></tr><tr><td>

Status

</td><td>

Current status of the business location whether In progress, Operational, non-operational, or closed.**Note:** When the status is non-operational, dealer service advisors and dealer sales agents of this location can't access claim services or active campaigns in the dealer portal.

</td></tr><tr><td>

Description

</td><td>

Description of the business location.

</td></tr></tbody>
</table>**Parent Topic:**[Repair form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/manufacturing/repair-form.md)

