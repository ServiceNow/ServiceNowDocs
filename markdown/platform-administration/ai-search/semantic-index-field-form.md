---
title: Semantic Index Field form
description: The Semantic Index Field form enables you to define a semantic index field for use in an AI Search semantic index configuration.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/ai-search/semantic-index-field-form.html
release: brazil
product: AI Search
classification: ai-search
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Reference, AI Search, Search administration, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
---

# Semantic Index Field form

The Semantic Index Field form enables you to define a semantic index field for use in an AI Search semantic index configuration.

To learn about defining and modifying semantic indexing settings for an indexed source, see [Configure semantic indexing settings for an indexed source](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/configure-semantic-indexing-ais.md). For details on semantic index configuration fields, see [Semantic Index Configuration form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/semantic-index-configuration-form.md).

**Note:** This form is only available when the AI Search Semantic Controller plugin \(com.glide.ais.semantic\_search\) is active on your instance. To activate this plugin, your instance must have at least one [ServiceNow Otto® application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/platform-now-assist-landing.md) installed.

<table id="table_t1b_wjh_xcc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Semantic Index Name

</td><td>

The name of the semantic index defined in the semantic index field's parent semantic index configuration. This field is automatically set.

</td></tr><tr><td>

Source

</td><td>

ServiceNow AI Platform® source table whose value you want to include in the semantic index.

</td></tr><tr><td>

Type

</td><td>

Type of object to index for semantic vector search.-   Default value: **Field**
-   Supported values:
    -   **Field**: Field from the ServiceNow AI Platform source table specified by your **Source** selection.
    -   **Attachment**: Attachments from the ServiceNow AI Platform source table specified by your **Source** selection.
-   Type: choice list

</td></tr><tr><td>

Application

</td><td>

Application scope for the semantic index field record. This field is automatically set.

</td></tr><tr><td>

Order

</td><td>

Order of concatenation for this field's value relative to the values of other semantic index fields defined in the same semantic index configuration. Fields with lower values appear first in the concatenation. This field's value is only meaningful when **Truncate** or **Full Text** is selected from **Chunking Strategy** for the semantic index field's parent semantic index configuration.

-   Supported values: Any positive integer
-   Type: integer

</td></tr><tr><td>

Field

</td><td>

Name of the source table field to include in the semantic index. This field's value will be handled according to the parent semantic index configuration's specified **Chunking configuration for embedding** settings. This field is automatically set to **attachment\_body** when **Attachment** is selected from **Type**.

</td></tr></tbody>
</table>**Parent Topic:**[AI Search reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/ai-search/reference-ais.md)

