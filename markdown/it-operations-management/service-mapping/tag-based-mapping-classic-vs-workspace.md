---
title: Classic and workspace tag-based mapping
description: Compare classic and workspace tag-based mapping to choose a flow. Both flows share the same service families and tag categories.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/service-mapping/tag-based-mapping-classic-vs-workspace.html
release: australia
product: Service Mapping
classification: service-mapping
topic_type: concept
last_updated: "2026-11-04"
reading_time_minutes: 3
breadcrumb: [Choose the right method for discovering and mapping services, Exploring Service Mapping, Service Mapping, ITOM Visibility, IT Operations Management]
---

# Classic and workspace tag-based mapping

Compare classic and workspace tag-based mapping to choose a flow. Both flows share the same service families and tag categories.

You can map service instances using tags in the classic Service Mapping interface or in the Service Mapping workspace. Both flows store service families, tag categories, and service instances in the same tables. Records you create in one flow appear in the other.

Both flows require the service\_mapping\_admin role.

## Differences between the flows

The following table compares the flows.

<table id="table_tag_flows_comparison"><thead><tr><th>

Area

</th><th>

Classic flow

</th><th>

Workspace flow

</th></tr></thead><tbody><tr><td>

Where you work

</td><td>

**Service Mapping** &gt; **Administration** &gt; **Tag-based Service Families**

</td><td>

**Workspaces** &gt; **Service Mapping**, then the Tag-based service mapping \(\[Omitted image "tag-outline-24.svg"\] Alt text: tag icon\) icon in the navigation pane

</td></tr><tr><td>

Requirements

</td><td>

Activated Service Mapping plugin. For activation steps, see [Request Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/t_ActivateServiceMappingPlugin.md).

</td><td>

Service Mapping Plus version 1.16.3 or later. For installation steps, see [Install Service Mapping Plus](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/install-service-mapping-plus.md).

</td></tr><tr><td>

Tag categories

</td><td>

You create tag categories before you create the service family.

</td><td>

You select an existing tag category or create a new one while you create service maps.

</td></tr><tr><td>

Service family

</td><td>

You create and name the service family first, then define its tag categories.

</td><td>

The workspace creates the service family, which you name, when you map the selected candidates.

</td></tr><tr><td>

Overview of tag-based services

</td><td>

List views of service families and service instances.

</td><td>

A dashboard with widgets, a graph, and list pages for service maps, service families, and tag categories.

</td></tr><tr><td>

Tasks

</td><td>

-   Create a service family, define its tag categories, and map the service candidates into service instances. For the steps, see [Map service instances using tags with classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/map-service-tag.md).
-   Add, remove, or change the tag categories of a service family. For the steps, see [Modify or update tag definitions for tag-based mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/modify-tag-category-family.md).
-   Generate new service candidates and recreate services after tag definitions change. For the steps, see [Remap tag-based service instances](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/remap-tag-based-services-tag-changes.md).

</td><td>

Select or create tag categories, find service candidates, and map them into service instances. For the steps, see [Map your service instances using tags in the Service Mapping Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/map-tag-based-services-workspace.md).

</td></tr></tbody>
</table>## Choosing a flow

Use the workspace flow if Service Mapping Plus version 1.16.3 or later is installed. Use the classic flow if your instance doesn't have that version.

For general information about tag-based discovery, see [Tag-based discovery in Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/tag-based-mapping.md) for the classic flow and [Tag-based discovery for the Service Mapping Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/tag-discovery-service-mapping-workspace.md) for the workspace flow.

