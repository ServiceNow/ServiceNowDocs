---
title: Configure number of records to display in search suggestions
description: As an administrator, configure the sn\_lg\_cf\_workspace.workspace\_typeahead\_list\_count system property to specify the number of records that appears in the suggestion list of a typeahead search in legal requests.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/legal-request-management/confg-no-of-rec-in-search-suggestions.html
release: australia
product: Legal Request Management
classification: legal-request-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, Legal Request Management, Legal Service Delivery, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Configure number of records to display in search suggestions

As an administrator, configure the sn\_lg\_cf\_workspace.workspace\_typeahead\_list\_count system property to specify the number of records that appears in the suggestion list of a typeahead search in legal requests.

## Before you begin

Role required: sn\_lg\_cf\_workspace.admin

## Procedure

1.  Navigate to **All** and enter `sys_properties.list` in the navigation filter.

    The System Properties \[sys\_properties\] table appears.

2.  In the **Name** column, search for the `sn_lg_cf_workspace.workspace_typeahead_list_count` property.

3.  Select the property.

4.  In the **Value** field, specify the number of records to display in the suggestion list of a typeahead search.

5.  Select **Update**.


**Parent Topic:**[Configuring Legal Request Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-request-management/legal-ops-administration.md)

