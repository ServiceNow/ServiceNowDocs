---
title: Components installed with Workplace Visitor Management
description: Several types of components are installed with the Workplace Visitor Management application, including tables, user roles, and business rules.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/workplace-visitor-management/components-installed-with-workplace-visitor-mgmt.html
release: brazil
product: Workplace Visitor Management
classification: workplace-visitor-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Reference, Workplace Visitor Management, Workplace Service Delivery, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Components installed with Workplace Visitor Management

Several types of components are installed with the Workplace Visitor Management application, including tables, user roles, and business rules.

**Note:** The Application Files table lists the components that are installed with this application. For instructions on how to access this table, see [Find components installed with an application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/find-components.md).

Demo data is available for this feature.

## Roles installed with Workplace Visitor Management

**Note:** In Workplace Visitor Management version 2.0.0 or later, the role and access control model has been updated. The update includes 90 role bindings, 15 new security attributes, and additional portal and internal-user roles such as visitor public, kiosk viewer, internal user, and agent roles. Phone number and visitor photo access controls have been tightened, and requirements tables are restricted to admin access. Verify required-role callouts in your procedures against the updated V2 ACL set.

<table id="table_wfr_4yr_cnb"><thead><tr><th>

Role title \[name\]

</th><th>

Description

</th><th>

Contains roles

</th></tr></thead><tbody><tr><td>

Workplace visitors admin\[sn\_wsd\_visitor.admin\]

</td><td>

As an admin, you can:-   Has complete access to the application.
-   Perform all actions of a Visitor manager.
-   Access visitor logs.
-   Configure application settings.
-   View and manage the related record producers.

</td><td>

-   sn\_wsd\_visitor.manager
-   catalog\_editor
-   catalog\_admin

</td></tr><tr><td>

Workplace visitors manager\[sn\_wsd\_visitor.manager\]

</td><td>

As a manager, you can:-   Perform all actions of a Visitor staff.
-   Create, review and assign visitor policies that a visitor must accept before visiting the location.
-   View, manage, and update visitor registrations.
-   View the Visitor Reception Dashboard.
-   Register visitors.

</td><td>

sn\_wsd\_visitor.staff

</td></tr><tr><td>

Workplace reception staff\[sn\_wsd\_visitor.staff\]

</td><td>

As a reception staff, you can:-   View, manage, and update visitor registrations.
-   View and update visitor records.
-   Register visitors
-   View the Visitor Reception Dashboard.
-   Print badges for visitors.

</td><td>

sn\_wsd\_core.workplace\_user

</td></tr></tbody>
</table>## Tables installed with Workplace Visitor Management

<table id="table_fbz_45z_vdb"><thead><tr><th>

Table

</th><th>

Description

</th></tr></thead><tbody><tr><td>

User Visitor\[sn\_wsd\_visitor\_m2m\_user\_visitor\]

</td><td>

Stores information about the link between a visitor and an employee. The employee must have specified this information while registering the visitor.

</td></tr><tr><td>

Organization\[sn\_wsd\_visitor\_organization\]

</td><td>

Stores information about the visitor's organization, such as the organization's name and description.

</td></tr><tr><td>

Visit\[sn\_wsd\_visitor\_visit\]

</td><td>

Stores information about the visit. Each visitor is linked to a visit. A visit can hold multiple visitors.

</td></tr><tr><td>

Visitor\[sn\_wsd\_visitor\_visitor\]

</td><td>

Stores information about all the visitors who have visited. An employee can reuse the visitor details for future registrations.

</td></tr><tr><td>

Visitor Registration\[sn\_wsd\_visitor\_visitor\_registration\]

</td><td>

Stores information about all the visitor registrations created in the application.

</td></tr><tr><td>

Visit Log\[sn\_wsd\_visitor\_visit\_log\]

</td><td>

Stores information about the state changes that were logged during a visit.

</td></tr><tr><td>

Policy\[sn\_wsd\_visitor\_policy\]

</td><td>

Stores information about all the visitor policies created in the application.

</td></tr><tr><td>

Location Policy\[sn\_wsd\_visitor\_m2m\_location\_policy\]

</td><td>

Stores information about the visitor policies added to workplace locations.**Warning:** In Workplace Visitor Management version 2.0.0 or later, this table has been removed. Policy-to-location assignment is no longer supported through this table.

</td></tr><tr><td>

Visitor Policy Confirmation\[sn\_wsd\_visitor\_visitor\_policy\_confirmation\]

</td><td>

Stores information about all the confirmations received for a visitor policy.

</td></tr><tr><td>

Invitations\[sn\_wsd\_visitor\_invitation\]

</td><td>

Stores information about all the invitations and the linked visit records.

</td></tr><tr><td>

Kiosk Page Configurations\[sn\_wsd\_visitor\_page\_configuration\]

</td><td>

Stores information about the pages created for Workplace Services Kiosk.

</td></tr><tr><td>

Kiosk Checkin Flow Configurations\[sn\_wsd\_visitor\_checkin\_flow\_configuration\]

</td><td>

Stores information about the check-in flows created for Workplace Services Kiosk.

</td></tr><tr><td>

Kiosk Checkout Flow Configurations\[sn\_wsd\_visitor\_checkout\_flow\_configuration\]

</td><td>

Stores information about the check-out flows created for Workplace Services Kiosk.

</td></tr><tr><td>

Kiosk Authentication Option\[sn\_wsd\_visitor\_authentication\_option\]

</td><td>

Stores information about the authentication options created for the Workplace Services Kiosk.

</td></tr><tr><td>

Visitor Authentication Option\[sn\_wsd\_visitor\_page\_m2m\_authentication\_option\]

</td><td>

Stores information about authentication options added to an authentication page configuration.

</td></tr><tr><td>

Kiosk Next Step\[sn\_wsd\_visitor\_next\_step\]

</td><td>

Store information about the next steps added to an end page configuration.

</td></tr><tr><td>

Visitor User\[sn\_wsd\_visitor\_user\]

</td><td>

Stores information about visitor user records. Added in Workplace Visitor Management version 2.0.0 or later.

</td></tr><tr><td>

Visitor Type\[sn\_wsd\_visitor\_type\]

</td><td>

Stores information about visitor type configurations. Added in Workplace Visitor Management version 2.0.0 or later.

</td></tr><tr><td>

Visitor Auth\[sn\_wsd\_visitor\_auth\]

</td><td>

Stores authentication information for visitors. Added in Workplace Visitor Management version 2.0.0 or later.

</td></tr><tr><td>

Visit Requirements\[sn\_wsd\_visitor\_visit\_requirements\]

</td><td>

Stores information about the visit requirements configured for a visit. Added in Workplace Visitor Management version 2.0.0 or later.

</td></tr><tr><td>

Visit Requirements Item\[sn\_wsd\_visitor\_visit\_requirements\_item\]

</td><td>

Stores information about individual items within a visit requirements record. Added in Workplace Visitor Management version 2.0.0 or later.

</td></tr><tr><td>

Requirements Instance\[sn\_wsd\_visitor\_requirements\_instance\]

</td><td>

Stores information about instances of visit requirements applied to visitor registrations. Added in Workplace Visitor Management version 2.0.0 or later.

</td></tr><tr><td>

HTML Signing Template\[sn\_wsd\_core\_html\_signing\_template\]

</td><td>

Stores HTML-based signing templates used to capture visitor signatures during policy acknowledgment. Added in Workplace Visitor Management version 2.0.0 or later.

</td></tr></tbody>
</table>**Parent Topic:**[Workplace Visitor Management references](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/workplace-visitor-management/workplace-visitor-mgmt-references.md)

**Related topics**  


[Properties installed with Workplace Visitor Management]()

[Kiosk Check-in Flow Configuration form]()

[Kiosk Check-out Flow Configuration form]()

[Kiosk Page Configuration form]()

[Kiosk Page Customizations]()

[Location Policy form]()

[New visit form]()

[Additional requirement form]()

[About visit-related tables]()

[Differences between Workplace Visitor Management versions]()

