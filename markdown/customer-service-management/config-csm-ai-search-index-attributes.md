---
title: Remove fields from the Indexed Source list
description: The indexed sources for the Contact, Account, and Consumer tables include attributes that remove most fields from AI Search indexing. To make a field searchable, you can remove the field entry from the Indexed Source list.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/customer-service-management/config-csm-ai-search-index-attributes.html
release: australia
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 1
breadcrumb: [Using AI Search with CSM Configurable Workspace, Set up CSM Configurable Workspace, CSM Configurable Workspace, Organize agent workspaces, Configure, Customer Service Management]
---

# Remove fields from the Indexed Source list

The indexed sources for the Contact, Account, and Consumer tables include attributes that remove most fields from AI Search indexing. To make a field searchable, you can remove the field entry from the Indexed Source list.

## Before you begin

Role required: ais\_admin, admin

## About this task

Changes to the following tables reduce indexing and improve AI Search performance:

-   Contact \[customer\_contact\]
-   Account \[customer\_account\]
-   Consumer \[csm\_consumer\]

Most of the fields in these tables have an attribute that is set to **no\_text\_index**. This attribute setting removes the fields from AI Search indexing, reducing system event queue load and indexing overhead. To include one or more of these fields in AI Search, you can remove the field entry from the Indexed Sources list for the selected table.

For more information about indexed sources, see the following topics:

-   [Indexed sources in AI Search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/indexed-sources-ais.md)
-   [Using AI Search with CSM Configurable Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/csm-config-workspace-ai-search.md)

## Procedure

1.  Navigate to **All** &gt; **AI Search** &gt; **AI Search Index** &gt; **Indexed Sources**.

2.  Select an indexed source in the Name column.

3.  Select the Field Settings &amp; Mappings related list.

4.  Select the desired field entry from the list.

5.  In the Actions on selected rows menu at the top of the related list, select **Delete**.

6.  Select **Index Selected Tables** to queue an indexing task for the table.


