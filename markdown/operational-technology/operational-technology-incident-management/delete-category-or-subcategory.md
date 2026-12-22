---
title: Delete a category or subcategory
description: Delete an Operational Technology incident category or subcategory if your organization no longer uses that category or subcategory.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/operational-technology/operational-technology-incident-management/delete-category-or-subcategory.html
release: brazil
product: Operational Technology Incident Management
classification: operational-technology-incident-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Incident categories and subcategories, Configure, Operational Technology Incident Management, Operational Technology]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Delete a category or subcategory

Delete an Operational Technology incident category or subcategory if your organization no longer uses that category or subcategory.

## Before you begin

-   Set the application scope to **Operational Technology Incident Management**.
-   Role required: admin or sn\_ot\_incident\_admin

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Choice Lists**.

2.  Set the condition filters to **\[Table\] \[is\] \[sn\_ot\_incident\]** and **\[Element\] \[is\] \[category\]** or **\[Element\] \[is\] \[subcategory\]**.

3.  Point to the category or subcategory record that you want to delete and select the check box.

4.  In the Actions on selected rows menu, select **Delete**.


## Result

The deleted category or subcategory is no longer available on an Operational Technology incident record.

**Parent Topic:**[Incident categories and subcategories](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/operational-technology/operational-technology-incident-management/ot-incident-categories-subcategories.md)

