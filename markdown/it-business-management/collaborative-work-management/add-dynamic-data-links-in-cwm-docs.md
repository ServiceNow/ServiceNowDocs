---
title: Add dynamic data to CWM Docs
description: Add references to application records or fields in CWM Docs to keep documentation current without manual updates. You can add references from any table on your ServiceNow instance you have access to, with no setup or configuration needed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/collaborative-work-management/add-dynamic-data-links-in-cwm-docs.html
release: brazil
product: Collaborative Work Management
classification: collaborative-work-management
topic_type: task
last_updated: "2026-12-03"
reading_time_minutes: 2
keywords: [dynamic data, dynamic record, dynamic field, record reference, Docs]
breadcrumb: [Collaborate with Docs, Use, Collaborative Work Management \(CWM\), Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Add dynamic data to CWM Docs

Add references to application records or fields in CWM Docs to keep documentation current without manual updates. You can add references from any table on your ServiceNow instance you have access to, with no setup or configuration needed.

## Before you begin

[Create a Doc in CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/collaborative-work-management/create-a-doc-in-cwm.md)

Role required: sn\_cwm.cwm\_user

## About this task

A hover popover displays the details of the mentioned record, providing quick access to additional information without leaving the current context. Clicking the dynamic data opens it in a new tab but if there is a comment on it, the comment is expanded. Keyboard navigation is supported.

For records on tables that extend the Task table, such as incidents, the popover shows the record's table and number. It also shows its short description, and its State, Priority, Due date, Assigned to, and Description fields. Fields that you can't read aren't shown.

For records on other tables, the popover shows the table name and the record's display value. It also shows up to five fields from the table's list layout, including any changes you have made to that layout.

You can also reference a single field of a record instead of the entire record. Field references are useful when only one detail matters in the context of your Doc. For example, in a project status Doc, you can reference the State field of a change request to show where the change stands. You can also reference the Assigned to field of an incident to show who owns the resolution. Readers see the information they need right where they're reading, without opening the record or asking for an update. Because the reference comes from the record itself, the Doc stays accurate as the work progresses, and you don't have to copy details by hand.

\[Omitted image "cwm-docs-dynamic-field.png"\] Alt text: Dynamic linking the Assigned to field of an incident record in CWM Docs.

## Procedure

1.  Navigate to **Workspaces** &gt; **Collaborative Work Management**.

2.  From the Spaces menu, navigate to the Space where your Doc is located and open it.

3.  Select the page or subpage where you want to add the dynamic data link.

4.  Place the cursor where you want to add the dynamic data and type the slash command \( `/`\).

5.  Select the **Mention a record** option.

6.  Select the record in a table or field in a record that you want to reference.

    1.  In the Search field, enter the table or record name and select it.

    2.  Continue navigating through the hierarchy of fields or related records to access the field or record you want to reference and select it.

7.  To close the panel without adding a reference, press **Esc**.


## Result

The record or record field is added to the Doc.

\[Omitted image "cwm-docs-dynamic-record.png"\] Alt text: Dynamic data from an incident record in CWM Docs.

**Parent Topic:**[Collaborative documentation using CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/collaborative-work-management/cwm-docs.md)

