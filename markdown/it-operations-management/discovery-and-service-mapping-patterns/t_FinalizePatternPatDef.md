---
title: Finalize a pattern
description: After you finish defining your pattern, make it ready for use by Service Mapping and Discovery.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery-and-service-mapping-patterns/t\_FinalizePatternPatDef.html
release: australia
product: Discovery and Service Mapping Patterns
classification: discovery-and-service-mapping-patterns
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Discovery patterns used by ITOM Visibility, ITOM Visibility, IT Operations Management]
---

# Finalize a pattern

After you finish defining your pattern, make it ready for use by Service Mapping and Discovery.

## Before you begin

Role required: pd\_admin

## About this task

There are several ways to finalize a pattern after creating or modifying it:

-   Saving — Save all the information you defined for the pattern creating a draft. You can continue working on the pattern draft at any time. Service Mapping and Discovery do not use the pattern draft for discovery and mapping.
-   Discarding changes — If you realized that the changes you made to a pattern are incorrect, you can discard them.
-   Checking — Actually run the pattern on the relevant configuration item \(CI\) to check that the operations that you defined for it are correct. Check your pattern before activating it. This option is available only for application patterns used by Service Mapping.
-   Publishing — Make Service Mapping and Discovery use this pattern for discovery and mapping. A new version of this pattern is created. The state of the pattern version used previously changes to History.

## Procedure

1.  On the pattern definition form, complete your pattern definition by performing one or more of the following actions.

<table id="choicetable_q3r_gb2_h5"><thead><tr><th align="left" id="d561690e106">

To accomplish this

</th><th align="left" id="d561690e109">

Do this

</th></tr></thead><tbody><tr><td id="d561690e115">

**Save the pattern**

</td><td>

Click **Save**.

</td></tr><tr><td id="d561690e127">

**Discard unwanted changes**

</td><td>

Click **Discard**.

</td></tr><tr><td id="d561690e139">

**Check the pattern \(only for application patterns used by Service Mapping\)

**

</td><td>

1.  Click **Check Pattern**.
2.  Enter parameters for connecting to this CI.
3.  Click **Connect**.
4.  Wait for Pattern Designer to run the pattern and check that there are no errors.
5.  Troubleshoot any errors. If there are no errors, you can publish or save your pattern.


</td></tr><tr><td id="d561690e178">

**Publish the pattern**

</td><td>

Click **Publish**.

</td></tr></tbody>
</table>    \[Omitted image "PatDefSaveCheckActivate.png"\] Alt text: The Publish, Check Pattern, and Save buttons.

2.  Close the Pattern Designer tab.


**Parent Topic:**[Discovery patterns used by ITOM Visibility](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/c_MappingPatternsCustomization.md)

**Previous topic:**[Fine-tune patterns using traffic-based discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/connection-section-traffic-based.md)

**Next topic:**[Copy patterns from one instance to another](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/export-patterns.md)

