---
title: Operational Technology Unified Map inclusion rules
description: Inclusion rules for the Operational Technology \(OT\) Unified Map determine which configuration items and relationships appear in a map view.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/operational-technology/industrial-workspace/unified-maps-inclusion-rules.html
release: brazil
product: Industrial Workspace
classification: industrial-workspace
topic_type: concept
last_updated: "2026-12-11"
reading_time_minutes: 1
keywords: [Unified Map, Unified Map inclusion rules]
breadcrumb: [Setting up the Operational Technology Unified Map experience, Configure, Industrial Workspace, Operational Technology]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Operational Technology Unified Map inclusion rules

Inclusion rules for the Operational Technology \(OT\) Unified Map determine which configuration items and relationships appear in a map view.

## OT Unified Map inclusion rules

The OT Unified Map displays a graphical, hierarchical representation of Configuration Management Database \(CMDB\) configuration items \(CIs\) and the relationships connecting them.

-   There are no built-in exclusion rules that restrict the map to specific CI classes or relationship types.
-   The map can render any CI class and any relationship.
-   The map's rendered content can still be influenced by its configuration, including Class Profiles that determine which layers are displayed.


## Difference from other OT maps

The OT Unified Map includes a shipped script that changes how equipment model entities are represented visually.

-   Other OT maps display the entity path.
-   The OT Unified Map displays entity names instead of the entity path and enables you to adjust the hierarchy levels shown.

The OT Unified Map provides a more direct view of the entities and their relationships while enabling you to control how much of the hierarchy users explore.

## Visibility of non-hardware CIs

Non-hardware CIs may not display in a unified map. However, their visibility depends on the Class Profile configuration, which defines which layers should be displayed for a particular CI class.

The relevant layers are the following:

-   Service Instance \(Application instance\)
-   Business
-   Infrastructure

For example, the cmdb\_ci\_service\_discovered class represents a mapped application service \(service instance\). Its Class Profile can be configured to display only Service Mapping data, without infrastructure elements.

If a non-hardware CI belongs to a layer that is not enabled in the applicable Class Profile, it won't appear in that map view. This may happen even though the CI and its relationship exist in the CMDB.

For information about the Unified Map attributes and CI relationships, see [View the attributes of a CI or a relationship](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/unified-map-show-attributes.md).

**Parent Topic:**[Setting up the Operational Technology Unified Map experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/industrial-workspace/setting-up-unified-maps-experience.md)

