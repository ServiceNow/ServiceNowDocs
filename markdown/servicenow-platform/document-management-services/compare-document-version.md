---
title: Compare document versions
description: Document version comparison enables you to view differences between two versions of a document, highlighting changes such as added, removed, or modified content.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/document-management-services/compare-document-version.html
release: brazil
product: Document Management Services
classification: document-management-services
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 1
breadcrumb: [Document versions, Document repository, Use, Document Management, Document Services, Manage content capabilities, Extend ServiceNow AI Platform capabilities]
---

# Compare document versions

Document version comparison enables you to view differences between two versions of a document, highlighting changes such as added, removed, or modified content.

## Before you begin

Role required: admin

## About this task

In the navigation filter, enter `sys_properties.list` and verify the **glide.documents.compare.enabled** property is set to **true**.

## Procedure

1.  [Create an experience for UI Builder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/create-experience.md).

2.  Or use an existing experience.
3.  In the experience, create a page using the Attachment template.

    1.  Ensure that the URL field is set to Attachment.

    2.  In the form that opens, give any name like "Compare Doc Files".

    3.  Click **Next** and keep the other values as they are.

4.  Select the workspace and open the record.

5.  Select the document from the list in the **Documents** tab.

    **Note:** The related list for the workspace should be configured to show Documents in the related list

6.  Select the **Versions** tab.

7.  Select **Compare**.

8.  Select the **Source version** and the **Target version** you want to compare.

    **Note:**

    -   Both versions must be in the same format. Only `.doc` and `.docx` formats are supported.
    -   The page size is limited to 500 pages.
    -   The file size is limited to 25 MB.
9.  A new **Compare** tab opens showing the comparison summary with **Total changes**, **Edited**, **Deleted**, and **Format changes**.

10. Review the changes.

    To hide the redlines, select **Hide redlines**.

11. To download the document, select **Download redlined document** showing the changes.


**Parent Topic:**[Document versions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/document-mgt-versions.md)

