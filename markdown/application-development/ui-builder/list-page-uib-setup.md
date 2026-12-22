---
title: List page template setup
description: Configure the reusable page template in your experience with different values and behaviors than those provided by default.These properties are available for configuration for the page template.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/list-page-uib-setup.html
release: brazil
product: UI Builder
classification: ui-builder
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [UIB Setup Information, UI Builder, Builder library, Developing your application, Classic app development, Building applications]
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
---

# List page template setup

Configure the reusable  page template in your experience with different values and behaviors than those provided by default.

## Before you begin

Role required: workspace\_admin or ui\_builder\_admin

## Procedure

1.  
**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## List page template properties

These properties are available for configuration for the  page template.

### Properties

-   **actionConfigId**

    System ID of the *sys\_ux\_action\_config* record. Use this property to set the declarative actions that appear in the UI action bar component.

    Data type: string

-   **highlightedValueConfigId**

    System ID of the *sys\_ux\_highlighted\_value\_config* record. Use this property to set the UX Highlighted Value Configurations record into the workspace.

    Data type: string

-   **listConfigId**

    System ID of the *sys\_ux\_list\_menu\_config* record. Use this property to set the configuration for the list menu component in a UIB experience.

    Data type: string

-   **routeConfigId**

    System ID of the *sys\_ux\_dynamic\_route\_config* record. This property sets the UX Dynamic Route Configurations record into the workspace.

    Data type: string

-   **routeParentTables**

    Comma separated list of parent tables, such as **task** or **kb\_knowledge**. The tables in this property are used to resolve the relationship between parent and child tables during form navigation.

    Data type: string


