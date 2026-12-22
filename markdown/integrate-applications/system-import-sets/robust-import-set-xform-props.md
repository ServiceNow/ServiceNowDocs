---
title: Robust import set transformer properties
description: Properties that define the types of updates that are permitted.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/system-import-sets/robust-import-set-xform-props.html
release: brazil
product: System Import Sets
classification: system-import-sets
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Robust Import Set Transformers, Import sets, Imports, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Robust import set transformer properties

Properties that define the types of updates that are permitted.

## Properties for CI reclassification

To configure properties, navigate to **System Import Sets** &gt; **Administration** &gt; **Robust Import Set Transformers**.

The properties defined in the Robust Import Set Transformers form are at the IRE payload level and apply to all rows for the given import. If you define properties at the individual item level using IntegrationHub ETL, they take priority over properties defined at the IRE payload level. For more details about CI reclassification, see, [CI reclassification during IRE processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/c_CIReclassification.md).

<table id="table_t2x_kth_krb"><thead><tr><th>

Name

</th><th>

Value

</th><th>

Description

</th></tr></thead><tbody><tr><td>

ire.input.items.settings.updateWithoutDowngrade

</td><td>

true/false

</td><td>

Valid values:

-   true: Update the item but don’t permit a downgrade.
-   false: Update the item and permit a downgrade.

 Default: false

</td></tr><tr><td>

ire.input.items.settings.updateWithoutUpgrade

</td><td>

true/false

</td><td>

Valid values:

-   true: Update the item but don’t permit an upgrade.
-   false: Update the item and permit an upgrade.

 Default: false

</td></tr><tr><td>

ire.input.items.settings.updateWithoutSwitch

</td><td>

true/false

</td><td>

Valid values:

-   true: Update the item but don’t permit class switching.
-   false: Update the item and permit class switching.

 Default: false

</td></tr><tr><td>

ire.input.items.classDowngrade

</td><td>

true/false

</td><td>

Valid values:

-   true: Update the CI class to a class that is higher in the class hierarchy, and the newly assigned class is a parent of the current class.
-   false: Update the item but don’t permit a class downgrade.

 Default: false

</td></tr><tr><td>

ire.input.items.classUpgrade

</td><td>

true/false

</td><td>

Valid values:

-   true: Update the CI class to a class that is higher in the class hierarchy, and the newly assigned class is a parent of the current class.
-   false: Update the item but do permit a class downgrade.

 Default: false

</td></tr><tr><td>

ire.input.items.classSwitch

</td><td>

true/false

</td><td>

Valid values:

-   true: Update the attribute. The newly assigned class is in a different branch in the class hierarchy and has a different set of attributes than the current class.
-   false: Update the attributes but don’t permit a class switch.

 Default: false

</td></tr><tr><td>

ire.skip\_sys\_object\_source\_matching

</td><td>

true/false

</td><td>

Determines whether IRE identification processes have the priority in being used to uniquely identify CIs in a payload, over the use of **sys\_object\_source** lookup.

 When set to true, the system prioritizes sending any payload that contains a criterion attribute to be processed by IRE identification instead of using **sys\_object\_source** lookup. This can be useful in situation that can potentially generate duplicate CIs. For example, using sources in which identifying attributes are changing while the source native key isn't.

 However, when **source\_native\_key** is the only identifiable attribute \(for example, if none of the identification rules can run because attributes and values for rule identifiers aren't present in the payload\), then **source\_native\_key** is used for identification even when the property is set to **true**.

 -   Type: true \| false
-   Default: false
-   Learn more: 
-   Location: [Add to System Properties \[sys\_properties\]](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_AddAPropertyUsingSysPropsList.md) table.

</td></tr></tbody>
</table>