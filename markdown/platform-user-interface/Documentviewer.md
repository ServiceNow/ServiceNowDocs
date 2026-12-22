---
title: Document Viewer
description: Document Viewer enables you to view documents directly in the ServiceNow AI Platform rather than having to download them.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-user-interface/Documentviewer.html
release: brazil
topic_type: concept
last_updated: "2026-11-25"
reading_time_minutes: 3
breadcrumb: [Forms in the classic environment, Working in the classic environment, Working in Core UI, Configure UIs and portals, Configure user experiences]
---

# Document Viewer

Document Viewer enables you to view documents directly in the ServiceNow AI Platform rather than having to download them.

Document Viewer is available in the Classic UI, Service Portals and WorkspaceService Portal, and Workspace.

The default file size is 50 MB and is configurable through the **maximumFileSize** property and **com.snc.documentviewer.size\_limit\_mb**.. To use Document Viewer, enable it at instance level.You can view the following file types:

-   MS Word \(.doc\) and \(.docx\)
-   MS PowerPoint \(.ppt\) and \(.pptx\)
-   MS Excel \(.xls\) and \(.xlsx\)
-   PDF
-   TXT
-   PNG
-   JPEG
-   MP4

**Note:** The JPEG file supports image rotation and zoom actions.

1.  Navigating to **System Properties** and search for **com.snc.documentviewer.default**.
2.  Set the value to `classic`.

Other document types, for example, .zip or .exe files, are automatically downloaded without requiring Document Viewer. Document Viewer converts Word documents and spreadsheets to PDF first to view them. This might take some time to render the file the first time.

\[Omitted image "DocViewerPDFView.png"\] Alt text: Viewing a PDF file in Document Viewer

**Note:**

You can download any document, but you can view only supported file types.

## Document Viewer features

The Smart Documents Agent \(Now Assist in Document Management, plugin com.sn.document.genai\) provides four features, and it works only inside the Document Viewer. The following features are available in Document Viewer across Workspace, Classic UI, and Service Portals:

-   Document summary in text and voice- a concise summary of the attached document.
-   Voice and text-based Q&amp;A- answers to specific questions about the document. A summary request with a specific format or length is handled as Q&amp;A.
-   Document FAQ- frequently asked questions generated from the content.
-   Document Redaction- sensitive content detected by AI, or a keyword or category that you name.

Limits and prerequisites:

-   The agent only answers questions about the loaded document.
-   Which features you see depends on the features allowed for your role.
-   Users without redaction access are told they don't have permission to redact.
-   Ask Otto \(summary, FAQ, and Q&amp;A\) supports files up to 10 MB, and PDF, Word, Excel, PowerPoint, JPEG, and PNG formats.

|Icon|Description|
|----|-----------|
|\[Omitted image "IconDocViewerToggleSidebar.png"\] Alt text: Sidebar toggle icon to preview all the pages in the document|Toggle the sidebar to see a preview of all the pages in the document.|
|\[Omitted image "IconDocViewerDownloadAttch.png"\] Alt text: Icon to download the attachment|Download the attachment.|
|\[Omitted image "IconDocViewerPreviousPg.png"\] Alt text: Page up or page down icons to scroll the page|Page up or down using the arrow buttons. You can also scroll or use your keyboard arrow keys.|
|\[Omitted image "IconDocViewerClockwise.png"\] Alt text: Icon to rotate document page|Rotate the page to the right.|
|\[Omitted image "IconDocViewerUnClockwise.png"\] Alt text: Icon to rotate page|Rotate the page to the left.|
|\[Omitted image "IconDocViewerMagnification.png"\] Alt text: Icons to zoom in or zoom out of the document|Zoom in or out of the document.|
|\[Omitted image "IconDocViewerFitWidth.png"\] Alt text: Icon to increase the page display to full width|Increase the page to the full width of Document Viewer.|
|\[Omitted image "IconDocViewerSearch.png"\] Alt text: Search bar with arrows to toggle to the next search result|Search for keywords in the document. Use the arrows to toggle to the next search result.|

-   **[Enable Document Viewer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/enable-document-viewer.md)**  
Enable Document Viewer to view documents directly rather than download them to view them in their native applications.
-   **[Document Viewer plugins](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/doc-viewer-plugins.md)**  
With Document Viewer, you can view documents directly in the ServiceNow Platform rather than having to download them. Two new plugins enhance the experience and provide more options for document viewing. You can collaborate with other people, copy, delete, restore, and view version history directly in a ServiceNow instance.
-   **[View attachments with Document Viewer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/view-attachment-doc-viewer.md)**  
View documents within the platform using Document Viewer rather than having to download them to your own file system.
-   **[Disable Document Viewer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/disable-doc-viewer.md)**  
Disable Document Viewer at the instance level to disable it or at table level to disable it for specific tables within the instance.

**Parent Topic:**[Forms in the classic environment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/c_UsingForms.md)

**Related topics**  


[View attachments with Document Viewer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/view-attachment-doc-viewer.md)

[Enable Document Viewer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-user-interface/enable-document-viewer.md)

