---
title: Redact data from a PDF document
description: Redact sensitive content from a PDF document by drawing over areas manually or searching for a keyword. Redaction is available in UI16 and workspaces.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/document-management-services/redact-sensitive-data.html
release: brazil
product: Document Management Services
classification: document-management-services
topic_type: task
last_updated: "2026-11-25"
reading_time_minutes: 2
keywords: [redact, sensitive data, PDF, document redaction]
breadcrumb: [Redact sensitive data from documents, Use, Document Management, Document Services, Manage content capabilities, Extend ServiceNow AI Platform capabilities]
---

# Redact data from a PDF document

Redact sensitive content from a PDF document by drawing over areas manually or searching for a keyword. Redaction is available in UI16 and workspaces.

## Before you begin

Document Management must be installed.

The PDF must be fully loaded, not password-protected, and the viewer must not be in compare mode.

For Document Management documents, the version must be in Published or Draft state and you must have write access to the record.

Role required: write access on the parent record

## About this task

The **Redact a PDF** button appears in the viewer toolbar and in the tools drop-down when all prerequisites are met. Only PDF files are supported. Password-protected PDFs are not supported.

To use AI to detect sensitive content automatically, see [Redact sensitive data from documents using AI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/redact-sensitive-data-using-AI.md).

## Procedure

1.  Navigate to the record that has the PDF attachment.

2.  Open the PDF in Document Viewer.

3.  Select **Redact a PDF** from the viewer toolbar or from the tools drop-down.

    The redaction panel opens.

4.  Mark the content to redact.

    -   To redact a specific area, select **Draw and redact** and draw over the area.
    -   To redact by keyword, enter the keyword in the **Search a keyword to redact** field and select the search icon.

        **Note:** Keyword search can miss text that is split across multiple lines and text that appears only in images.

5.  Assign a redaction code to the marked content.

    Redaction codes come from the active records in the Redaction Codes table. To add or modify codes, see [Add or modify redaction codes for sensitive data redaction](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/add-or-modify-redaction-codes.md).

6.  To remove a mark, select the undo icon \[Omitted image "redact-undo-icon.png"\] Alt text:.

7.  Select **Apply redaction**.

    **Warning:** Applied redactions can't be changed. Verify all marks before applying.

8.  Select **Save changes**.

    The save behavior depends on the document type:

    -   For a Document Management document in Draft state, saving replaces the draft version.
    -   For a Document Management document in Published state, saving creates a new version and retires the current one.
    -   For a regular attachment, saving creates a new redacted attachment linked to the record. The original attachment is kept.
9.  To discard all marks without saving, select the close icon \[Omitted image "redact-close-icon.png"\] Alt text: in the redaction panel.


**Parent Topic:**[Redact sensitive data from documents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/data-redaction-documents.md)

