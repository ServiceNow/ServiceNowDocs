---
title: Configure governance field maps
description: Add the Governed Change field to the alignment integration so that governance decisions stay in sync between planning items and the epics that deliver them.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/enable-gvrnc-for-plng-items.html
release: brazil
topic_type: task
last_updated: "2026-12-12"
reading_time_minutes: 1
breadcrumb: [Configure, Enterprise Change Governance, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure governance field maps

Add the **Governed Change** field to the alignment integration so that governance decisions stay in sync between planning items and the epics that deliver them.

## Before you begin

-   If your organization works with planning items such as epics and capabilities, generate the default mapping configurations. For more information, see [Generate default mapping configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/scenario-planning-in-spw/generate-default-mapping-configurations.md).
-   Role required: admin

## Procedure

1.  Navigate to **All** &gt; **Strategic Planning** &gt; **Integrations**.

2.  Select **ServiceNow Internal** to view the alignment integrations for the internal applications.

3.  Select **rm\_epic** map from the Table Maps related list.

4.  In the field maps, add **governed\_change** to the Alignment table column and Execution table column.

5.  Select **Both** in the Flow type.

    The completed configuration reflects the governed\_change entry in the Field map table, as shown in the following image.

    \[Omitted image "image.governed\_change\_field\_mapping"\] Alt text: Field mapping for governance change.


