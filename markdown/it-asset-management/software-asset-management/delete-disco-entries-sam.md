---
title: Delete uninstalled software from the Software Installation table
description: When using Discovery to monitor installed applications, it automatically deletes any uninstalled software from the Software Installation table. Use this method when you manually need to delete a software installation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/software-asset-management/delete-disco-entries-sam.html
release: brazil
product: Software Asset Management
classification: software-asset-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Software Asset Management administration, Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Delete uninstalled software from the Software Installation table

When using Discovery to monitor installed applications, it automatically deletes any uninstalled software from the Software Installation table. Use this method when you manually need to delete a software installation.

Manually delete a software record by directly editing the Software Installations \[cmdb\_sam\_sw\_installations\] table. To delete all records for a specific CI, you can use the API.

## Edit the table

1.  Navigate to the Software Installations table \[cmdb\_sam\_sw\_installations\] by going to **All** &gt; **cmdb\_sam\_sw\_installations.LIST**.
2.  Find and select the software to delete by activating the left-side check box.
3.  Use the **Actions on selected rows** dropdown to select **Delete**.

## Use the API to delete a software record for a specific CI

1.  Use the REST Table API `api/now/table/cmdb_sam_sw_install?sysparm_query=installed_on%3D28c9c3b8c0a8000b009b2d941d7e3ee9` to query and identify the list of software installs on a specific CI.For more information on the REST endpoint API, see [Table API-GET](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/c_TableAPI.md).
    1.  Specify the table name \(Software Installation \[cmdb\_sam\_sw\_install\] table\) and query parameters. For the query parameters, specify either the sys\_id of the CI or a list of fields that are separated by commas such as publisher, version, and product on which you want to perform the delete operation.
    2.  After entering the query parameters, send the request. You get a response in a JSON format listing of all the software installations for that specific CI. You can view the sys\_id for all the software installations in the response.
2.  Based on the response, identify the sys\_ids of the software installations that are deleted on a CI. Only the sys\_ids of those software installations must be passed through the Delete API.
3.  Use the Delete API request.setEndpoint\('http://xyz/api/now/table/cmdb\_sam\_sw\_install/728e87dafd841010fa9bea491bfdc1ff'\); request.setHttpMethod\('DELETE'\); to delete the software installs from the Software Installation \[cmdb\_sam\_sw\_install\] table. xyz in the URL refers to your ServiceNow instance.
    1.  Specify the table name \(Software Installation \[cmdb\_sam\_sw\_install\] table\) and the sys\_ids of the software installations that are deleted on the CIs.
    2.  Send the request. The software installations are deleted from the Software Installation \[cmdb\_sam\_sw\_install\] table.

**Parent Topic:**[Software Asset Management administration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/c_SAMAdministration.md)

