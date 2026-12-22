---
title: ServiceNow CPQ source line configuration field mappings
description: Source line configuration field mappings set configuration fields from values in the request that starts a configuration. This reference describes how mappings are created, exported, imported, and deployed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/order-management/source-line-config-field-mappings.html
release: australia
topic_type: reference
last_updated: "2026-12-04"
reading_time_minutes: 2
keywords: [source line configuration field mappings, source line, configuration field, field mapping, sync, blueprint]
breadcrumb: [Set up blueprints, ServiceNow CPQ Configurator, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# ServiceNow CPQ source line configuration field mappings

Source line configuration field mappings set configuration fields from values in the request that starts a configuration. This reference describes how mappings are created, exported, imported, and deployed.

## How mappings are created

A mapping connects a value in the request to a field on a blueprint. Mappings are stored for each blueprint.

Blueprint sync creates default mappings. For a product picker, sync maps the quantity of each line to the quantity subfield of the picker. For the root product, sync maps the record number and the line number to the description subfield of the picker. For each characteristic that has a supported input type, sync maps the characteristic code to the characteristic field.

|Mapping type|Mapping path|Target field|Source|
|------------|------------|------------|------|
|Product picker quantity|`attributes.quantity.value`|`<picker>.quantity`|`CONTEXT_LINE_VARIABLE`|
|Root record number|`attributes.record_number.value`|`<picker>.description`|`CONTEXT_LINE_VARIABLE`|
|Root line number|`attributes.line_number.value`|`<picker>.description`|`CONTEXT_LINE_VARIABLE`|
|Characteristic|Characteristic code|Characteristic field variable name|`CONTEXT_LINE_CHARACTERISTIC`|

Sync creates mappings only with the `CONTEXT_LINE_VARIABLE` and `CONTEXT_LINE_CHARACTERISTIC` sources.

## Mapping properties

The exported CSV file has these columns for each mapping.

|Column|Description|
|------|-----------|
|**unique\_identifier**|The node ID of the product that the mapping applies to.|
|**mapping**|The path to the value in the request, such as `attributes.quantity.value`.|
|**target\_field**|The variable name of the blueprint field that receives the value.|
|**synced**|Sync writes `FALSE` for each mapping it creates.|

The exported CSV file does not contain the entity ID.

## Export with a blueprint

When you export a blueprint, the export file includes a CSV file of its mappings. The CSV file is at `blueprints/<blueprint-variable-name>/srcLineCfgFieldMappings/srcLineCfgFieldMappings.csv` in the export.

If the blueprint has no mappings, the export does not include the CSV file.

The CSV file uses this header row:

```
unique_identifier,mapping,target_field,synced
```

## Import with a blueprint

Mappings are imported with a blueprint only when the blueprint is in the configuration scope and the tenant has source lines enabled.

The import reads the CSV file that the blueprint import file names for mappings. If that file is not in the import zip file, the import shows a warning and skips the mappings. If a row fails, the import shows an error for that row.

If the blueprint import is destructive, the mappings import also runs as destructive.

## Deployed file

When you deploy a blueprint, its mappings are written to the blueprint's aux file. The mappings are grouped by unique identifier, and then by mapping path. Each entry has a target field and a field type. The field type is `picker` when the target is a product picker, and `simple` otherwise.

```
{
  "<uniqueIdentifier>": {
    "<mapping>": {
      "targetField": "<variableName>",
      "fieldType": "picker" or "simple"
    }
  }
}
```

