---
title: Deleting tag-based items in the Service Mapping Workspace
description: Delete tag-based service maps, service families, and tag categories in the Service Mapping workspace. Deleting each item affects its related records differently.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/it-operations-management/service-mapping/tag-based-mapping-delete-workspace.html
release: zurich
product: Service Mapping
classification: service-mapping
topic_type: concept
last_updated: "2026-11-04"
reading_time_minutes: 1
breadcrumb: [Using Service Mapping, Service Mapping, ITOM Visibility, IT Operations Management]
---

# Deleting tag-based items in the Service Mapping Workspace

Delete tag-based service maps, service families, and tag categories in the Service Mapping workspace. Deleting each item affects its related records differently.

Role required: service\_mapping\_admin

## Tag-based service maps

The Tag-based service maps list provides the **Delete service** action for the selected service maps. The form of a service map provides the **Delete** action.

The deleted service no longer exists, and neither do its service components and CI associations. The CIs that carry the tags aren't deleted. The service candidate that you mapped it from stays in its service family and is available to map again. If the tags no longer match the candidate, updating the candidates removes it.

## Service families

The form of a service family provides the **Delete** action. A confirmation message explains that deleting the family detaches all mapped services from it, and that these services still exist and continue to update.

Deleting a family removes its service candidates and its tag category assignments. The tag categories themselves remain.

The mapped services are detached from the family, but they still exist. Service Mapping continues to update them using the original tag definition, and they remain on the Tag-based service maps list. To remove them, delete the services.

## Tag categories

The Tag categories list provides the **Delete** action for the selected categories.

You can't delete a tag category in either of the following cases:

-   The category is assigned to a service family. Remove the category from the family first.
-   A service, including a detached service, uses the category. Delete those services first.

## Dashboard counts

Detached services still count in the Tag-based service maps widget because they remain tag-based services.

**Parent Topic:**[Using Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-operations-management/service-mapping/using-service-mapping.md)

**Related topics**  


[Edit a tag-based service family in the Service Mapping Workspace]()

[Tag-based mapping in the Service Mapping Workspace]()

