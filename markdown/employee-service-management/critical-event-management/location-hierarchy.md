---
title: Location hierarchy and child locations
description: The list of impacted people is populated based on the selected location and includes individuals from any child locations in the Location \[cmn\_location\] table hierarchy.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/critical-event-management/location-hierarchy.html
release: brazil
product: Critical Event Management
classification: critical-event-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, Critical Event Management, Health and Safety, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Location hierarchy and child locations

The list of impacted people is populated based on the selected location and includes individuals from any child locations in the Location \[cmn\_location\] table hierarchy.

The Location table supports a hierarchical parent-child structure, so child locations are nested under primary parent locations. Each child location can also have its own child locations.

When a critical event is assigned to a parent location, the system automatically includes all individuals associated with that location and any child locations. For example, selecting USA as the parent location \(Location1\) would include child locations such as California \(Location2\).

To configure, see [Define a location hierarchy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-network-inventory/define-tni-locations.md)

