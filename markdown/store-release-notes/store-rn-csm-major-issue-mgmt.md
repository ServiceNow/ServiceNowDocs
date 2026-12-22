---
title: Major Issue Management release notes
description: Version history for the ServiceNow Major Issue Management application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-csm-major-issue-mgmt.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 1
breadcrumb: [ServiceNow Store - Customer Service Management version history release notes, ServiceNow Store version history release notes]
---

# Major Issue Management release notes

Version history for the ServiceNow® Major Issue Management application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

-   **Version 4.2.2 - December 2026**

    Major Issue Management v4.2.2 includes the following fixes. When the sn\_majorissue\_mgt.enable\_case\_type\_for\_major\_case property was not set, which is the default, approving a Major Case Candidate or creating child cases from a Major Case still used case type–specific tables. Both actions now use the base Customer Service Case table \(sn\_customerservice\_case\) unless an admin explicitly turns that property on. Access to the child case creation confirmation page \(sn\_majorissue\_mgt\_childcase\_creation\_confirmation\) is now restricted to users with the sn\_majorissue\_mgt.major\_issue\_manager role, so other logged-in users can no longer open it or start child case creation.

-   **Version 4.2.1 - September 2026**
    -   Changed:
        -   Major case managers can now create child cases for affected business locations.
        -   Child cases are automatically attached to the major case, with recipient lists for business locations created and linked when a proactive case is accepted.
        -   Recipient lists are deleted when the major case is closed. The workflow now supports business organizations alongside accounts and consumers.
-   **Version 4.1.0 - July 2026**
    -   Changed: Internal code updates with no impact to existing functionality or user-facing behavior.
    -   Fixed: Defect fix - When a Major Case is accepted via the "Approve Major Case Candidate" UI action, the suggested child cases \(SMCs — cases whose suggested\_major\_case points at the candidate\) were not being promoted \(linked as children\) to the major case.
-   **Version 4.0.0 - June 2026**
    -   New: Added new reference field on Case \(sn\_customerservice\_case\) table: 'Suggested major case'
    -   Changed: Added logic to maintain 'Suggested major case' through a Major Case's lifecycle \(major\_case\_state as Proposed or Accepted\)
-   **Version 3.0.1 - April 2026**

    New: Enhanced major case creation to support consistent case types across related cases. Key actions include creating major cases with the same case type as the original, ensuring child cases inherit the major case's type.

-   **Version 2.0.0 - March 2026**

    A set of capabilities used to manage customer-facing communications and resolution processes for common issues.


**Parent Topic:**[ServiceNow Store - Customer Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-csm.md)

