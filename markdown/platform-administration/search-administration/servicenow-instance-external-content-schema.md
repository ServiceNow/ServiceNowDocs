---
title: ServiceNow instance external content schema
description: AI Search uses a schema when indexing content items retrieved by a ServiceNow instance external content connector. You can use these schema fields in search source filters and see them on search results for indexed content items.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/search-administration/servicenow-instance-external-content-schema.html
release: brazil
product: Search Administration
classification: search-administration
topic_type: reference
last_updated: "2026-11-20"
reading_time_minutes: 11
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [ServiceNow instance external content connector, Configure, External Content Connectors, Search administration, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# ServiceNow instance external content schema

AI Search uses a schema when indexing content items retrieved by a ServiceNow instance external content connector. You can use these schema fields in search source filters and see them on search results for indexed content items.

You can't modify the ServiceNow external content schema.

Each schema field has a label, such as **Item Type**, a name, such as **item\_type**, and a value that may be empty. Some schema fields support multiple values.

**Note:** Search results for indexed content items don't necessarily include values for all of the listed schema fields. Reasons why fields may be missing on search results include:

-   Some schema fields are only applicable to particular source content item types, and aren't included in search results for items of other types.
-   Field-level access control lists \(ACLs\) defined for source content item fields block access, so the equivalent schema fields aren't populated in search results.

## Common schema fields

These schema fields exist for many external content connectors and aren't specific to the ServiceNow instance external content connector.

<table id="table_l21_s1x_glc"><thead><tr><th>

Schema field label and name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Author ID \(author\_id\)

</td><td>

The sys\_id of the user who created the source content item, from the item's **sys\_created\_by** field value.

</td></tr><tr><td>

Author Name \(author\_name\)

</td><td>

Name of the user who created the source content item, from the item's **sys\_created\_by** field value.

</td></tr><tr><td>

Connector Configuration ID \(connector\_configuration\_id\)

</td><td>

The sys\_id of the external content connector that indexed the source content item.This field's value is set by the ServiceNow instance external content connector. It's not derived from the source content item.

</td></tr><tr><td>

Contributor IDs \(contributor\_ids\)

</td><td>

The sys\_ids of users who modified the source content item, from the item's **sys\_created\_by** and **sys\_updated\_by** field values.

</td></tr><tr><td>

Contributor Names \(contributor\_names\)

</td><td>

Names of users who modified the source content item, from the item's **sys\_created\_by** and **sys\_updated\_by** field values.

</td></tr><tr><td>

Created on \(created\_on\)

</td><td>

Creation date and time for the source content item, from the item's **sys\_created\_on** field value.

</td></tr><tr><td>

File Extension \(file\_extension\)

</td><td>

File extension derived from the source content item's **file\_name** field value.This field is only populated for attachment source content items.

</td></tr><tr><td>

Icon Filename \(icon\_filename\)

</td><td>

Filename for the search result's icon.This field's value is set by the ServiceNow instance external content connector. It's not derived from the source content item.

</td></tr><tr><td>

Icon Formats \(icon\_format\)

</td><td>

Format for the search result's icon.This field's value is set by the ServiceNow instance external content connector. It's not derived from the source content item.

</td></tr><tr><td>

Icon Sys ID \(icon\_sys\_id\)

</td><td>

Sys\_id for the search result's icon.This field's value is set by the ServiceNow instance external content connector. It's not derived from the source content item.

</td></tr><tr><td>

Item Type \(item\_type\)

</td><td>

String identifying the source content item's type.-   **Knowledge article**

`KB article`

-   **Service Catalog item**

`Service catalog item`

-   **Incident**

`Incident`

-   **Attachment**

`Attachment`


</td></tr><tr><td>

Keywords \(keywords\)

</td><td>

Values from the source content item's **sys\_tags** field.

</td></tr><tr><td>

Mime Type \(mime\_type\)

</td><td>

MIME type from the source content item's **content\_type** field value.This field is only populated for attachment source content items.

</td></tr><tr><td>

Modified on \(modified\_on\)

</td><td>

Last modification date and time for the source content item, from the item's **sys\_updated\_on** field value.

</td></tr><tr><td>

Reindex Required \(reindex\_required\)

</td><td>

Option indicating whether the content item needs to be reindexed by running a full content crawl.This field's value is set by the ServiceNow instance external content connector. It's not derived from the source content item.

</td></tr><tr><td>

Source Name \(source\_name\)

</td><td>

Name of the external content connector that indexed the source content item.This field's value is set by the ServiceNow instance external content connector. It's not derived from the source content item.

</td></tr><tr><td>

Source Type \(source\_type\)

</td><td>

Type of the external content connector that indexed the source content item. For the ServiceNow external content connector, this type is `ServiceNow`.This field's value is set by the ServiceNow instance external content connector. It's not derived from the source content item.

</td></tr><tr><td>

Source URL \(source\_url\)

</td><td>

Base URL of the ServiceNow AI Platform instance from which the source content item was retrieved.This field's value is set by the ServiceNow instance external content connector. It's not derived from the source content item.

</td></tr><tr><td>

Title \(title\)

</td><td>

Text displayed for the search result's title link. Format depends on the source content item's type:-   **Knowledge article**

The article's **number** and **short\_description** field values.

-   **Service Catalog item**

The item's **sys\_name** field value.

-   **Incident**

The incident record's **number** and **short\_description** field values.

-   **Attachment**

The attachment's **file\_name** field value.


</td></tr><tr><td>

URL \(url\)

</td><td>

Relative URL for the search result's title link. Value depends on the source content item's type:-   **Knowledge article**

`/nav_to.do?uri=kb_view.do%3Fsysparm_article%3D$number` \(where `$number` is the article's **number** field value\)

-   **Service Catalog item**

`/nav_to.do?uri=com.glideapp.servicecatalog_cat_item_view.do%3Fsysparm_id%3D$sysId` \(where `$sysId` is the item's **sys\_id** field value\)

-   **Incident**

`/now/sow/record/incident/$sysId` \(where `$sysId` is the incident record's **sys\_id** field value\)

-   **Attachment**

`/nav_to.do?uri=sys_attachment.do%3Fsys_id%3D$sysId` \(where `$sysId` is the attachment's **sys\_id** field value\)


</td></tr></tbody>
</table>## ServiceNow instance external content connector schema fields

These schema fields are specific to the ServiceNow instance external content connector.

Unless otherwise specified, each schema field's value comes from the equivalent field found on the source content item. The equivalent field is the source content item field whose name matches the portion of the schema field's name following the **ssmd\_** prefix. For example, the equivalent field for the **ssmd\_sys\_class\_name** schema field is the **sys\_class\_name** field on the source content item.

|Schema field label and name|Description|
|---------------------------|-----------|
|Active \(ssmd\_active\)|Value from the source content item's **active** field.|
|Category \(ssmd\_category\)|Value from the source content item's **category** field.|
|Category Label \(ssmd\_category\_display\_value\)|Value from the source content item's **category\_display\_value** field.|
|Category URL \(ssmd\_category\_link\)|Value from the source content item's **category\_link** field.|
|CMDB CI Label \(ssmd\_cmdb\_ci\_display\_value\)|Value from the source content item's **cmdb\_ci\_display\_value** field.|
|CMDB CI URL \(ssmd\_cmdb\_ci\_link\)|Value from the source content item's **cmdb\_ci\_link** field.|
|Comments \(ssmd\_comments\)|Value from the source content item's **comments** field.|
|Description \(ssmd\_description\)|Value from the source content item's **description** field.|
|Location Label \(ssmd\_location\_display\_value\)|Value from the source content item's **location\_display\_value** field.|
|Location URL \(ssmd\_location\_link\)|Value from the source content item's **location\_link** field.|
|Modification Count \(ssmd\_sys\_mod\_count\)|Number of times the source content item has been modified, from the item's **sys\_mod\_count** field value.|
|Number \(ssmd\_number\)|Value from the source content item's **number** field.|
|Package Label \(ssmd\_sys\_package\_display\_value\)|Value from the source content item's **package\_display\_value** field.|
|Package URL \(ssmd\_sys\_package\_link\)|Value from the source content item's **sys\_package\_link** field.|
|Protection Policy \(ssmd\_sys\_policy\)|Value from the source content item's **sys\_policy** field.|
|Short Description \(ssmd\_short\_description\)|Value from the source content item's **short\_description** field.|
|State \(ssmd\_state\)|Value from the source content item's **state** field.|
|Sys ID \(ssmd\_sys\_id\)|The sys\_id of the source content item, from the item's **sys\_id** field value. This differs from the sys\_id for the item's search result in AI Search.|
|Table \(ssmd\_sys\_class\_name\)|Table containing the source content item, from the item's **sys\_class\_name** field value.|
|Taxonomy Topic Label \(ssmd\_taxonomy\_topic\_display\_value\)|Value from the source content item's **taxonomy\_topic\_display\_value** field.|
|Taxonomy Topic URL \(ssmd\_taxonomy\_topic\_link\)|Value from the source content item's **taxonomy\_topic\_link** field.|

|Schema field label and name|Description|
|---------------------------|-----------|
|Helpful Count \(ssmd\_helpful\_count\)|Value of the source content item's **helpful\_count** field.|
|KB Article Author Label \(ssmd\_author\_display\_value\)|Value of the source content item's **author\_display\_value** field.|
|KB Article Author URL \(ssmd\_author\_link\)|Value of the source content item's **author\_link** field.|
|KB Article Category Label \(ssmd\_kb\_category\_display\_value\)|Value of the source content item's **kb\_category\_display\_value** field.|
|KB Article Category URL \(ssmd\_kb\_category\_link\)|Value of the source content item's **kb\_category\_link** field.|
|KB article generated with NOW Assist \(ssmd\_generated\_with\_now\_assist\)|Value of the source content item's **generated\_with\_now\_assist** field.|
|KB Article is Flagged \(ssmd\_flagged\)|Value of the source content item's **flagged** field.|
|KB Article is Latest \(ssmd\_latest\)|Value of the source content item's **latest** field.|
|KB Workflow State \(ssmd\_workflow\_state\)|Value of the source content item's **workflow\_state** field.|
|Knowledge Base Label \(ssmd\_kb\_knowledge\_base\_display\_value\)|Value of the source content item's **kb\_knowledge\_base\_display\_value** field.|
|Knowledge Base URL \(ssmd\_kb\_knowledge\_base\_link\)|Value of the source content item's **kb\_knowledge\_base\_link** field.|
|Publication Date \(ssmd\_published\)|Value of the source content item's **published** field.|
|Rating \(ssmd\_rating\)|Value of the source content item's **rating** field.|
|Retired on \(ssmd\_retired\)|Value of the source content item's **retired** field.|
|Revised by Label \(ssmd\_revised\_by\_display\_value\)|Value of the source content item's **revised\_by\_display\_value** field.|
|Revised by URL \(ssmd\_revised\_by\_link\)|Value of the source content item's **revised\_by\_link** field.|
|Scheduled Publication Date \(ssmd\_scheduled\_publish\_date\)|Value of the source content item's **scheduled\_publish\_date** field.|
|Source \(ssmd\_source\)|Value of the source content item's **source** field.|
|Topic \(ssmd\_topic\)|Value of the source content item's **topic** field.|
|Use Count \(ssmd\_use\_count\)|Value of the source content item's **use\_count** field.|
|Valid to \(ssmd\_valid\_to\)|Value of the source content item's **valid\_to** field.|

|Schema field label and name|Description|
|---------------------------|-----------|
|Access Type \(ssmd\_access\_type\)|Value of the source content item's **access\_type** field.|
|Item Availability \(ssmd\_availability\)|Value of the source content item's **availability** field.|
|Item Template \(ssmd\_template\)|Value of the source content item's **template** field.|
|Model Label \(ssmd\_model\_display\_value\)|Value of the source content item's **model\_display\_value** field.|
|Model URL \(ssmd\_model\_link\)|Value of the source content item's **model\_link** field.|
|No Search \(ssmd\_no\_search\)|Value of the source content item's **no\_search** field.|
|Owner Label \(ssmd\_owner\_display\_value\)|Value of the source content item's **owner\_display\_value** field.|
|Owner URL \(ssmd\_owner\_link\)|Value of the source content item's **owner\_link** field.|
|Price \(ssmd\_price\)|Value of the source content item's **price** field.|
|Service Catalogs \(ssmd\_sc\_catalogs\)|Value of the source content item's **sc\_catalogs** field.|
|Service Catalog Template Label \(ssmd\_sc\_template\_display\_value\)|Value of the source content item's **sc\_template\_display\_value** field.|
|Service Catalog Template URL \(ssmd\_sc\_template\_link\)|Value of the source content item's **sc\_template\_link** field.|
|Type \(ssmd\_type\)|Value of the source content item's **type** field.|
|Vendor Label \(ssmd\_vendor\_display\_value\)|Value of the source content item's **vendor\_display\_value** field.|
|Vendor URL \(ssmd\_vendor\_link\)|Value of the source content item's **vendor\_link** field.|

|Schema field label and name|Description|
|---------------------------|-----------|
|Activity Due \(ssmd\_activity\_due\)|Value of the source content item's **activity\_due** field.|
|Approval \(ssmd\_approval\)|Value of the source content item's **approval** field.|
|Approval Set at \(ssmd\_approval\_set\)|Value of the source content item's **approval\_set** field.|
|Assigned to Label \(ssmd\_assigned\_to\_display\_value\)|Value of the source content item's **assigned\_to\_display\_value** field.|
|Assigned to URL \(ssmd\_assigned\_to\_link\)|Value of the source content item's **assigned\_to\_link** field.|
|Assignment Group Label \(ssmd\_assignment\_group\_display\_value\)|Value of the source content item's **assignment\_group\_display\_value** field.|
|Assignment Group URL \(ssmd\_assignment\_group\_link\)|Value of the source content item's **assignment\_group\_link** field.|
|Business Duration \(ssmd\_business\_duration\)|Value of the source content item's **business\_duration** field.|
|Business Service Label \(ssmd\_business\_service\_display\_value\)|Value of the source content item's **business\_service\_display\_value** field.|
|Business Service URL \(ssmd\_business\_service\_link\)|Value of the source content item's **business\_service\_link** field.|
|Calendar Duration \(ssmd\_calendar\_duration\)|Value of the source content item's **calendar\_duration** field.|
|Caller ID Label \(ssmd\_caller\_id\_display\_value\)|Value of the source content item's **caller\_id\_display\_value** field.|
|Caller ID URL \(ssmd\_caller\_id\_link\)|Value of the source content item's **caller\_id\_link** field.|
|Closed at \(ssmd\_closed\_at\)|Value of the source content item's **closed\_at** field.|
|Closed by Label \(ssmd\_closed\_by\_display\_value\)|Value of the source content item's **closed\_by\_display\_value** field.|
|Closed by URL \(ssmd\_closed\_by\_link\)|Value of the source content item's **closed\_by\_link** field.|
|Comments and Work Notes \(ssmd\_comments\_and\_work\_notes\)|Value of the source content item's **comments\_and\_work\_notes** field.|
|Company Label \(ssmd\_company\_display\_value\)|Value of the source content item's **company\_display\_value** field.|
|Company URL \(ssmd\_company\_link\)|Value of the source content item's **company\_link** field.|
|Contact Type \(ssmd\_contact\_type\)|Value of the source content item's **contact\_type** field.|
|Due Date \(ssmd\_due\_date\)|Value of the source content item's **due\_date** field.|
|Escalation Level \(ssmd\_escalation\)|Value of the source content item's **escalation** field.|
|Expected Start \(ssmd\_expected\_start\)|Value of the source content item's **expected\_start** field.|
|Follow Up on \(ssmd\_follow\_up\)|Value of the source content item's **follow\_up** field.|
|Hold Reason \(ssmd\_hold\_reason\)|Value of the source content item's **hold\_reason** field.|
|Incident Impact \(ssmd\_impact\)|Value of the source content item's **impact** field.|
|Incident State \(ssmd\_incident\_state\)|Value of the source content item's **incident\_state** field.|
|Notify \(ssmd\_notify\)|Value of the source content item's **notify** field.|
|Opened at \(ssmd\_opened\_at\)|Value of the source content item's **opened\_at** field.|
|Opened by Label \(ssmd\_opened\_by\_display\_value\)|Value of the source content item's **opened\_by\_display\_value** field.|
|Opened by URL \(ssmd\_opened\_by\_link\)|Value of the source content item's **opened\_by\_link** field.|
|Parent Incident Label \(ssmd\_parent\_incident\_display\_value\)|Value of the source content item's **parent\_incident\_display\_value** field.|
|Parent Incident URL \(ssmd\_parent\_incident\_link\)|Value of the source content item's **parent\_incident\_link** field.|
|Problem Number Label \(ssmd\_problem\_id\_display\_value\)|Value of the source content item's **problem\_id\_display\_value** field.|
|Problem Number URL \(ssmd\_problem\_id\_link\)|Value of the source content item's **problem\_id\_link** field.|
|Reopened at \(ssmd\_reopened\_time\)|Value of the source content item's **reopened\_time** field.|
|Reopened by Label \(ssmd\_reopened\_by\_display\_value\)|Value of the source content item's **reopened\_by\_display\_value** field.|
|Reopened by URL \(ssmd\_reopened\_by\_link\)|Value of the source content item's **reopened\_by\_link** field.|
|Resolved at \(ssmd\_resolved\_at\)|Value of the source content item's **resolved\_at** field.|
|Resolved by Label \(ssmd\_resolved\_by\_display\_value\)|Value of the source content item's **resolved\_by\_display\_value** field.|
|Resolved by URL \(ssmd\_resolved\_by\_link\)|Value of the source content item's **resolved\_by\_link** field.|
|SLA Due at \(ssmd\_sla\_due\)|Value of the source content item's **sla\_due** field.|
|Subcategory \(ssmd\_subcategory\)|Value of the source content item's **subcategory** field.|
|Task Effective Number \(ssmd\_task\_effective\_number\)|Value of the source content item's **task\_effective\_number** field.|
|Task Priority \(ssmd\_priority\)|Value of the source content item's **priority** field.|
|Task Severity \(ssmd\_severity\)|Value of the source content item's **severity** field.|
|Task Urgency \(ssmd\_urgency\)|Value of the source content item's **urgency** field.|
|Work End \(ssmd\_work\_end\)|Value of the source content item's **work\_end** field.|
|Work Notes \(ssmd\_work\_notes\)|Value of the source content item's **work\_notes** field.|
|Work Start \(ssmd\_work\_start\)|Value of the source content item's **work\_start** field.|

<table id="table_kqs_1bx_glc"><thead><tr><th>

Schema field label and name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Attachment size \(bytes\) \(ssmd\_size\_bytes\)

</td><td>

Size of the attachment's content in bytes, from the source content item's **size\_bytes** field value.

</td></tr><tr><td>

Average Image Color \(ssmd\_average\_image\_color\)

</td><td>

Average color of the image, expressed as a hexadecimal color in \#RGB format, from the source content item's **average\_image\_color** field value.To learn about \#RGB format, see the [&lt;hex-color&gt; CSS type](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/hex-color) Mozilla developer resource.

This field is only populated for image attachments.

</td></tr><tr><td>

Displayed in Record’s Attachment List \(ssmd\_displayed\_in\_attachment\_list\)

</td><td>

Option indicating whether the attachment is displayed in its parent record, from the source content item's **displayed\_in\_attachment\_list** field value.Value is **false** if the attachment source record's **table\_name** field value begins with `invisible.` or **true** otherwise.

</td></tr><tr><td>

Image Height \(ssmd\_image\_height\)

</td><td>

Height of the image in pixels, from the source content item's **image\_height** field value.This field is only populated for image attachments.

</td></tr><tr><td>

Image Width \(ssmd\_image\_width\)

</td><td>

Width of the image in pixels, from the source content item's **image\_width** field value.This field is only populated for image attachments.

</td></tr><tr><td>

Parent Table \(ssmd\_table\_name\)

</td><td>

Table that contains the attachment, from the attachment source record's **table\_name** field value \(with the `invisible.` prefix stripped out if present\).

</td></tr></tbody>
</table>**Parent Topic:**[ServiceNow instance external content connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/search-administration/servicenow-instance-external-content-connector.md)

