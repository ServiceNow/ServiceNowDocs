---
title: HL7 FHIR Spoke release notes
description: Version history for the ServiceNow HL7 FHIR Spoke application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-csm-hl7-fhir-spoke.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 1
breadcrumb: [ServiceNow Store - Customer Service Management version history release notes, ServiceNow Store version history release notes]
---

# HL7 FHIR Spoke release notes

Version history for the ServiceNow® HL7 FHIR Spoke application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 2.0.5 - December 2026**

    Fixed: Improved FHIR resource synchronization accuracy.Updated the HL7 FHIR Spoke to ensure resource counts are consistent with the records retrieved during synchronization. This improves the reliability of the EMR Provider Directory Sync when processing healthcare organizations, practitioners, and practitioner roles.

-   **Version 2.0.0 - July 2026**
    -   HL7 FHIR Spoke gives integration teams a no-code way to connect ServiceNow to any FHIR R4-compliant EMR or health data system. Rather than writing custom REST calls, pagination logic, or FHIR resource parsers, admins configure one guided connection — URL, API version, and authentication — that every action on the instance shares.
    -   From there, Flow Designer actions can look up a single Organization, Location, Practitioner, or PractitionerRole by ID, or search and stream every matching record using standard FHIR filters, including an incremental "last updated since" option for keeping ServiceNow data current without full re-syncs. The result is accurate, up-to-date organization, facility, and care-team data available directly inside ServiceNow workflows.
    -   Because it is built on the FHIR R4 standard, HL7 FHIR Spoke works with any compliant EMR or health information system rather than locking customers into a single vendor integration, reducing the time and cost of standing up new healthcare data integrations.

**Parent Topic:**[ServiceNow Store - Customer Service Management version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-csm.md)

