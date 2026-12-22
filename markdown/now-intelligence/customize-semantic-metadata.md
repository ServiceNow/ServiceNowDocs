---
title: Customizing semantic metadata
description: Semantic metadata — descriptions, labels, and usage instructions — control how Query Generation interprets natural language questions. Customize these metadata to improve accuracy for your organization's terminology and data.Create custom entity descriptions in the Semantic Table Configuration table so that customizations can be transferred between instances via update sets.Create custom column descriptions and usage instructions in the Semantic Column Configuration table so that customizations can be transferred between instances via update sets.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/customize-semantic-metadata.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 10
keywords: [semantic metadata, semantic descriptions, semantic labels, usage instructions, entities, dimensions, query generation, update sets, semantic layer, entity descriptions, table descriptions, query generation, Semantic Table Configuration, update sets, semantic layer, column descriptions, usage instructions, query generation, dimensions, Semantic Column Configuration, update sets]
breadcrumb: [Tuning the semantic layer, Configure, Query Generation, ServiceNow Otto for Platform Analytics, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
solution_area: Data and Analytics
solution_area_id: SOLU028
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Customizing semantic metadata

Semantic metadata — descriptions, labels, and usage instructions — control how Query Generation interprets natural language questions. Customize these metadata to improve accuracy for your organization's terminology and data.

Both [entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/now-assist-platform-analytics-glossary.md) \(tables\) and [dimensions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/now-assist-platform-analytics-glossary.md) \(fields\) in the [semantic layer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/now-assist-platform-analytics-glossary.md) have three metadata fields that Query Generation uses when processing a question:

-   **Semantic Label**

    A short name or alias for the entity or dimension. Functions as a search keyword that helps AI search identify the correct table or field when a user's question does not match the default field label.

-   **Semantic Description**

    A natural-language description of what the entity or dimension represents in business terms. Provides context that helps the system distinguish between similar tables or fields.

-   **Semantic Usage Instructions**

    Instructions injected directly into the [LLM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/now-assist-platform-analytics-glossary.md) prompt when the entity or dimension is selected. Teaches the system how to query the data — for example, which operators to use, how to handle abbreviations, or how to expand hierarchical values.


## When to customize

Metadata is auto-generated and works well in its baseline state. Customize it only when you observe consistent, repeatable problems:

-   The system selects the wrong table or cannot find one — edit descriptions and labels
-   The wrong field is selected or a field is missing — edit descriptions and labels
-   Your organization uses different terminology than the auto-generated labels — edit labels
-   The right table or field is selected but the query is constructed incorrectly — edit usage instructions

**Note:** There are thousands of dimensions. Do not try to review them all. Focus on fields that appear in failing queries.

## Two methods for customizing metadata

Two methods are available. Editing the configuration tables is considered the default approach.

|Method|Tables|When to use|
|------|------|-----------|
|Edit records on the Semantic Table Configuration and Semantic Column Configuration tables|Semantic Table Configuration \[sn\_query\_gen\_table\_config\] and Semantic Column Configuration \[sn\_query\_gen\_column\_config\]|Update set compatible. Customizations can be included in update sets and transferred between instances. Overrides values set in the Entity and Dimension tables. Supports entity and dimension descriptions and dimension usage instructions. Doesn't support entity labels or usage instructions.|
|Edit records on the Entity and Dimension tables|Entity \[sn\_query\_gen\_entity\] and Dimension \[sn\_query\_gen\_dimension\]|Simpler. Suitable for testing on a single instance. These customizations cannot be transferred between instances. However, this is the only method for changing entity labels and entity-level usage instructions. Could be overridden by an update to the table from an upgrade.|

**Note:** Both methods require the sn\_query\_gen.admin role or higher.

## Writing effective descriptions

Follow these guidelines when writing semantic descriptions:

-   Keep descriptions to 1–2 sentences focused on how users refer to this data
-   Include common synonyms and abbreviations your users would say
-   Avoid full paragraphs. Concise descriptions match better than verbose ones

## Writing effective usage instructions

Follow these guidelines when writing semantic usage instructions:

-   Be specific and structured. Include rules, examples, and edge cases
-   Use numbered steps or labeled sections if the logic is complex
-   Include example user questions and what the query should look like
-   For free-text fields, specify matching strategy \(CONTAINS, exact match\) and expansion rules
-   Keep instructions focused on one entity or field's needs

## Usage instructions vs. Segments

Usage instructions teach the LLM how to query a field dynamically, allowing the LLM to handle many scenarios based on your rules. Segments hard-code specific filter values. For fields like free-text location, usage instructions are the correct approach because you cannot predefine every possible location query. Segments are better for fixed business terminology such as "Sev1" = priority 1.

## Semantic description

For an Incident entity, instead of using just "Incident table", use a description. For example, use "IT incidents, outages, service disruptions, and IT support tickets" to include terminology your users actually say.

## Data conventions in usage instructions

For a State field that stores abbreviations:

```
"Values in this field may be full state names or two-letter abbreviations (for example, 'California' or 'CA'). Always query for both forms. For country names, also include common aliases (for example, 'United Kingdom' OR 'UK')."
```

## Complex query logic in usage instructions

These usage instructions are for a free-text Approximate Location field with hierarchical expansion and synonym handling:

-   **Field: Approximate Location - Usage Instruction**

    The Approximate Location field is a non-normalized, free-text string. All queries must use case-insensitive CONTAINS matching and handle hierarchical expansion.

-   **Core Query Logic**
    1.  Identify the geographic entity \(Neighborhood, City, State, Country, Region, or Continent\).
    2.  Expand broader entities into explicit lists of sub-entities before querying.
    3.  Use OR logic for all expanded terms and synonyms.
-   **Expansion Rules**
    -   Continents: Expand to a list of all major countries within that continent.
    -   Regions: Expand to relevant states or countries \(for example, "Atlantic Coast" -&gt; NC, VA, FL, etc.\).
    -   States/Provinces: Include both full names and standard abbreviations \(for example, "North Carolina" OR "NC"\).
    -   Countries: Include common aliases \(for example, "UK" OR "United Kingdom"\).
-   **Implementation Pattern**

    1.  Extract geographic intent.
    2.  Classify entity level.
    3.  Expand downward \(Continent &gt; Country\) or include synonyms \(State &gt; Abbreviation\).
    4.  Construct a single query string using OR-based CONTAINS filters.
    Notice the pattern: the instruction defines rules and examples, and the LLM can handle many related queries dynamically based on the rules you provide. You teach the logic once, and the model applies it to any input.

-   **Examples of user questions converted to queries**
    -   User: "Show me things in Japan" → Query: location CONTAINS "Japan"
    -   User: "Show me things in Asian countries" → Decomposition: Asia -&gt; \[Japan, China, Indonesia...\] → Query: location CONTAINS "Japan" OR location CONTAINS "China" OR location CONTAINS "Indonesia"...

    -   User: "Show me things in North Carolina" → Query: location CONTAINS "North Carolina" OR location CONTAINS "NC"
    -   User: "Show me everything in Europe" → Decomposition: Europe &gt; \[UK, Spain, France, Germany...\] → Query: location CONTAINS "UK" OR location CONTAINS "United Kingdom" OR location CONTAINS "Spain" OR location CONTAINS "France"...

**Parent Topic:**[Tuning the semantic layer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/semantic-layer-tuning-overview.md)

**Related topics**  


[Roles, tables, and scheduled jobs included with Query Generation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/tables-sched-jobs-query-gen.md)

## Customize entity descriptions for the semantic layer

Create custom entity descriptions in the Semantic Table Configuration table so that customizations can be transferred between instances via update sets.

### Before you begin

Role required: sn\_query\_gen.admin or higher

### About this task

The Query Generation semantic layer uses natural-language descriptions to help AI understand what each table represents. By default, descriptions are auto-derived from the Field Label \[sys\_documentation\] table. However, you can override these descriptions with custom descriptions that better explain the business purpose of your tables. When you clear a custom description, the system falls back to the Field Label value.

This procedure uses the Semantic Table Configuration table. Customizations made this way can be transferred between instances via update sets and override descriptions set directly in the Entity table. For simpler, single-instance testing, you can edit the Semantic Description field directly in the Entity \[sn\_query\_gen\_entity\] table instead.

**Note:** Entity labels and entity-level usage instructions can only be set in the Entity \[sn\_query\_gen\_entity\] table. The Semantic Table Configuration table supports entity descriptions only.

### Procedure

1.  Navigate to **Query Generation** &gt; **Semantic Table Configuration**.

2.  Open the record for your table, or create a record if one does not exist.

    If creating a new record, set **Table Name** to your table name and **Enable Semantic Generation** to selected. For more information, see [Add a table to the semantic data layer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/add-table-semantic-layer.md).

3.  In the **Entity Semantic Description** field, enter your custom description.

    Maximum 4,000 characters. Write the description in plain business language that explains what the table represents, who uses it, and its business purpose.

4.  Select **Update**.

    The system automatically syncs the custom description to the entity record in the semantic layer.


### Result

The custom entity description is active and will be used by Query Generation when processing queries for this table. Because this customization is stored in the Semantic Table Configuration table, it can be included in an update set and transferred to other instances. For more information, see [System update sets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/system-update-sets.md).

### Entity descriptions

This example shows the difference between auto-generated and custom descriptions:

<table><thead><tr><th>

Table

</th><th>

Auto-generated \(poor\)

</th><th>

Custom \(good\)

</th></tr></thead><tbody><tr><td>

incident

</td><td>

Incident table

</td><td>

IT incidents, outages, service disruptions, and IT support tickets

</td></tr><tr><td>

`alm_ai_digital_asset`

</td><td>

Tracks records for AI digital assets.

</td><td>

Base inventory table for all AI-related digital assets within the AI Control Tower \(AICT\) governance framework. Each record represents an AI artifact — model, prompt, dataset, skill, agent, or tool — tracked for governance, compliance, and lifecycle management. Governance teams, product managers, and AI platform owners use this table for centralized AI inventory oversight, audit readiness, and traceability.

</td></tr></tbody>
</table>### What to do next

Test your custom description by asking questions about the table in Query Generation and verifying that the correct table is selected.

## Customize column descriptions and usage instructions

Create custom column descriptions and usage instructions in the Semantic Column Configuration table so that customizations can be transferred between instances via update sets.

### Before you begin

Role required: sn\_query\_gen.admin or higher

### About this task

The Query Generation semantic layer uses column descriptions and usage instructions to help AI understand what each field represents and how to query it. You can override the auto-generated descriptions from the `sys_documentation` table and add usage instructions that guide query construction.

This procedure uses the Semantic Column Configuration table. Customizations made this way can be transferred between instances via update sets and override descriptions and usage instructions set directly in the Dimension table. For simpler, single-instance testing, you can edit the Semantic Label and Semantic Usage Instructions fields directly in the Dimension \[sn\_query\_gen\_dimension\] table instead. Such changes might be overridden by changes to the Dimension table included in a plugin upgrade.

Use column configuration when you want to provide custom descriptions. Add usage instructions for query guidance, or deactivate specific columns without removing the entire table from the semantic layer.

### Procedure

1.  Navigate to **Query Generation** &gt; **Semantic Column Configuration**.

2.  Select **New**.

3.  In the Semantic Column Configuration form, fill in the following information.

    |Field|Description|
    |-----|-----------|
    |Table Name|The table the column belongs to. Must have an active entity in the semantic layer.|
    |Column Name|The column to configure. Use the database column name, not the display label.|
    |Semantic Description|Custom description of what the column represents in business terms. Overrides the auto-generated description from `sys_documentation`. Maximum 2,000 characters.|
    |Semantic Usage Instructions|Guidance to AI on how to use this column during query generation. Include preferred operators, expected value formats, and filtering behavior. Maximum 2,000 characters.|
    |Active|Whether the column configuration is applied. When cleared, the column falls back to auto-generated state.|

4.  Select **Submit**.

    The system automatically syncs the configuration to the corresponding dimension record in the semantic layer.


### Result

The custom column configuration is active and will be used by Query Generation when processing queries that involve this column. Because this customization is stored in the Semantic Column Configuration table, it can be included in an update set and transferred to other instances. For more information, see [System update sets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/system-update-sets.md).

### Column configurations

The following examples show effective column descriptions and usage instructions:

|Column|Type|Semantic Description|Usage Instructions|
|------|----|--------------------|------------------|
|`creation_type`|Choice|Indicates how the dataset was produced. Values: 'Curated' \(hand-selected\), 'Derived' \(transformed from existing datasets\), 'Synthetic' \(artificially generated\).|Leave empty — choice values are auto-populated by the system|
|`dataset_creation_date`|Date|The date the dataset itself was originally created or compiled, independent of when the asset record was added to the instance.|Use date operators \(&gt;=, &lt;=, BETWEEN\) with YYYY-MM-DD format.|
|`base_datasets`|Reference|A list of other AI dataset assets this dataset is derived from or built upon, representing dataset lineage.|Reference field. Use IS EMPTY to find original/root datasets. Use IS NOT EMPTY to find derived datasets.|

### What to do next

Test your column configuration by asking questions that involve this field in Query Generation and verifying that the correct filters are generated.

