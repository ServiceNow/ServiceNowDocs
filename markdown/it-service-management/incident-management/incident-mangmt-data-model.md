---
title: Incident Management data model
description: The Incident Management data model diagram shows the relationships between the tables within the application and provides an overall picture of how the Incident Management application operates.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-service-management/incident-management/incident-mangmt-data-model.html
release: australia
product: Incident Management
classification: incident-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [Incident Management data model]
breadcrumb: [Reference, Incident Management, IT Service Management]
---

# Incident Management data model

The Incident Management data model diagram shows the relationships between the tables within the application and provides an overall picture of how the Incident Management application operates.

## Data model

The incident management data model shows the tables and their relationships within the Incident Management application. The Incident Management application uses a flexible data model that you can extend to fit your needs.

The Incident Management data model has the following tables:

-   incident table: Extends the Task table. Refers to the sys\_user, change\_request, and problem tables.
-   kb\_template\_incident\_kcs\_article and kb\_template\_incident\_kcs\_article\_html table: Extends the kb\_knowledge table.
-   major incident trigger rules table: Extend the system metadata table.
-   incident\_task table: Extends the Task table. Its incident field references the incident table and links each incident task to its parent incident.

The two kinds of relationship exist in the data model. An extends relationship means a child table inherits all fields from a parent table. A refers relationship means a field on one table points to a record on another table.

**Parent Topic:**[Reference section for Incident Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/incident-management/reference-section-for-incident-management.md)

