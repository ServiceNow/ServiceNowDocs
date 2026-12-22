---
title: Collaborative documentation using CWM
description: Manage all kinds of documentation for work such as meeting notes, project requirements, or technical specifications using rich text Docs with real-time collaboration.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-business-management/collaborative-work-management/cwm-docs.html
release: australia
product: Collaborative Work Management
classification: collaborative-work-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 11
breadcrumb: [Use, Collaborative Work Management \(CWM\), Strategic Portfolio Management]
---

# Collaborative documentation using CWM

Manage all kinds of documentation for work such as meeting notes, project requirements, or technical specifications using rich text Docs with real-time collaboration.

Docs can be created within a Space, and organized into folders. Within a Space, you can create multiple Docs and within each Doc, you can create unlimited pages to help you effectively organize your information.

## Key features of Docs

-   Auto-save content. After you start editing, an indicator on the page shows **Saved** when your changes are saved, or **Changes not saved** if they couldn't be saved.
-   Live user presence: See who is viewing or editing the document in real time.
-   Inline comments: Leave comments on text in a document. Supported text types include plain text, hyperlinks, dynamic data, and text inside table cells.
-   Comment notifications: Get notified via email when someone @-mentions you in a comment or when a reply is added to a comment you created in a document.
-   Templates: Create and apply document templates.
-   Rich text formatting: Use the toolbar to format your text with paragraph styles, text formats, links, and text or background color, alignment and indent options, and bulleted or numbered lists. You can change the style of a list item and convert it into bold, italic, or underlined and change its background or text color. Only heading 1 through heading 4 are supported.
-   Block-level editing: Drag a block by its handle to move it. You can also move a block with the keyboard. See [Keyboard shortcuts in Docs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/cwm-docs.md).
-   Cross-references: Add references to other ServiceNow AI Platform tables to connect work across teams.
-   Slash command \(**/**\): Type `/` at the start of a line or after a space to open a menu of options. Keep typing to filter the options. Using this feature, you can:

    -   Mention a record
    -   Mention a user
    -   Format normal text and heading 1 through heading 4
    -   Insert a table
    -   Insert a bulleted list or numbered list
    -   Insert an image
    -   Insert a link
    The mentioned user is notified by email, with a link to view the doc that opens the page.

-   Copy and paste within Docs: Transfer text, images, lists, and tables between Docs pages. Comments on text are retained when you cut and paste the entire text bearing the comment within the same document. Comments aren't carried over when pasting into a different document and are removed when the text is copied and pasted.
-   Table features:
    -   Resize column width
    -   Add or remove rows and columns: Select a cell, and then select the **Table options** menu \(**...**\). You can insert a row above or below, insert a column to the left or right, or delete the row, the column, or the table.
    -   Add color to single or multiple cells: Select the cells, and then select the cell color option in the selection toolbar and choose a color.
    -   Copy and paste cell content:
        -   Copy from one cell and paste into multiple cells.
        -   Copy from multiple cells and paste into another set of cells.
        -   Copy multiple cells and paste as a new table in an empty block.

## Keyboard shortcuts in Docs

Use these keys to move around and format content in a Doc page. To see all the keyboard shortcuts available in Docs, select **Keyboard Shortcuts** from the three-dot menu of the Doc page.

<table id="table_docs_keyboard_shortcuts"><thead><tr><th>

Keys

</th><th>

Where

</th><th>

Result

</th></tr></thead><tbody><tr><td>

**Tab**

</td><td>

Text is selected

</td><td>

Moves focus to the formatting toolbar.

</td></tr><tr><td>

**Tab** or **Shift + Tab**

</td><td>

List item

</td><td>

Indents or outdents the item one level.

</td></tr><tr><td>

**Tab** or **Shift + Tab**

</td><td>

Table cell

</td><td>

Moves to the next or previous cell. In the last cell, **Tab** moves to the content after the table.

</td></tr><tr><td>

**Tab**

</td><td>

Paragraph, with no text selected

</td><td>

Inserts two spaces.

</td></tr><tr><td>

**Shift + Esc**

</td><td>

Anywhere in a block

</td><td>

Selects the whole block.

</td></tr><tr><td>

**Shift + Cmd + Up arrow** or **Shift + Cmd + Down arrow** \(macOS\)**Shift + Ctrl + Up arrow** or **Shift + Ctrl + Down arrow** \(other platforms\)

</td><td>

A block is selected

</td><td>

Moves the block above or below the block next to it. Select the block first with **Shift + Esc**.

</td></tr><tr><td>

Hold **Option** \(macOS\) or **Ctrl** \(other platforms\) when you start dragging.

</td><td>

In a block

</td><td>

Copies the selected block.

</td></tr><tr><td>

**Shift + arrow**

</td><td>

In a table

</td><td>

Selects multiple cells.

</td></tr><tr><td>

**Backspace** or **delete**

</td><td>

 

</td><td>

Deletes content from multiple cells.

</td></tr></tbody>
</table>## Images in Docs

Insert images into your Docs by uploading a file from your device, dragging or pasting an image into the page, or adding a web URL. Note that inserting Google Images links might not work. For more information, see [Add images in CWM Docs or download them](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/insert-images-in-cwm-docs.md).

## Copy and paste from external applications

Accelerate content migration by pasting content from external sources such as Microsoft Word documents directly into CWM Docs with formatting intact. Paragraphs, nested lists, tables, and images transfer cleanly, so you can avoid rebuilding the same structure from scratch.

Once content is pasted, you can delete sections, adjust formatting, or continue editing seamlessly. Teams can use this feature to consolidate scattered documentation into a single collaborative space.

## Inline comments

Add comments to specific text in documents to collaborate with other users, provide feedback, or track discussions without modifying the document content.

-   **Visual indication**

    Commented text displays with a yellow highlight and underline. Selecting the text darkens the highlight and opens a comment popover showing the comment thread. The popover closes when you click outside of it.

-   **Add a comment**

    Select text and select the Add comments icon from the inline toolbar. You can include hyperlinks by typing or pasting URLs directly into your comment. These links are automatically converted to a clickable format when you post the comment.

-   **Mention users**

    Type `@` followed by a name to mention someone in your comment. Select the user from the lookup that appears. Only active users are listed. Only users can be mentioned in a comment. Mentions are highlighted in the posted comment, and the mentioned users are notified by email.

-   **Edit your comments**

    If you're the owner of the comment, you can modify your comment text. Edited comments display an **Edited** indicator to show they have been updated.

-   **Comments on dynamic data**

    Add comments to dynamic data elements, such as references, links, and blocks of text that contain dynamic data. Click once to open the comment popover and click again to navigate to the referenced content.

-   **Comment restrictions**

    Overlapping comments on the same text are not supported—reply to existing threads instead. Comments cannot be added to non-text elements such as images and table cells, empty table cells, or selections that include multiple table cells.

-   **Show or hide highlights**

    Turn comment highlights on or off using the **Hide comment highlights** option in the three-dot menu. Switch between a marked-up view and a clean reading view.

-   **Export or duplication behavior**

    Comments and highlights are excluded when you export a document to PDF or duplicate it.

-   **Read-only access**

    You can add and manage comments on a document if you have read-only access to the document.

-   **Email notifications**

    Users are notified via email about the following comment activity on a document they are associated with.

    -   When a reply is added to your comment by another user.
    -   When a user is @-mentioned in a comment. Each mentioned user receives a separate notification. If you edit a comment to add @mention, only the newly mentioned user is notified.
    The notification includes up to 140 characters of the comment text and include the document name, workspace name, and the document path in the workspace hierarchy. Each notification includes a **View** button, selecting which takes you to the respective comment in the document.


## Dynamic data in Docs

Keep record information in your documentation current and reduce manual effort with the Dynamic data in Docs. You can now reference any ServiceNow application record and Docs will automatically reflect the latest updates from those records. For more information, see [Add dynamic data to CWM Docs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/add-dynamic-data-links-in-cwm-docs.md).

For example, if you add a reference to an Incident record, the reference shows the latest field information of the incident in Docs without requiring manual edits. Selecting the incident reference opens up the incident form so that you can view the full details of the incident and make any necessary changes.

\[Omitted image "cwm-docs-dynamic-record.png"\] Alt text: Dynamic linking an incident record in CWM Docs.

This feature reduces the need to switch between multiple ServiceNow applications within your instance. It maintains a single, reliable source of truth for collaborative work, keeping teams aligned and informed.

## Real-time collaboration within CWM Docs

With the feature of real-time collaboration, edit a Doc page concurrently with multiple other editors. Colored cursors denote the current location of each editor on the page. Each cursor is labeled with the editor's name, shortened to 20 characters. If an editor leaves the page or loses their connection, their cursor is removed within about two minutes. You can choose to show or hide these live presence indicators based on your preference while working on or reviewing the content of the page. To do so, select **Hide Live Presence** or **Show Live Presence** from the three-dot menu of the Doc page.

\[Omitted image "cwm-docs-rtc.png"\] Alt text: Doc real-time collaboration.

When editors change the page at the same time, their changes are merged automatically. If your changes repeatedly can't be saved, a message asks you to back up your work and reload the page. If your write access to the page is removed while you're editing, the page is set to read-only for you.

**Note:** Application performance may degrade with many concurrent editors.

## Draft content using ServiceNow Otto for CWM

Generate content with ServiceNow Otto for CWM directly in your Docs using custom prompts. In addition, summarize existing sections, elaborate where needed, and refine drafts to help improve your productivity.

You can interact with ServiceNow Otto directly in your Doc to create content, add context, or improve existing sections. This helps you draft faster, refine ideas, and keep your work relevant without leaving the page. For more information, see [Generate and improve Docs content with ServiceNow Otto \(CWM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/generate-summarize-and-refine-content-of-docs-with-now-assist.md).

## Generate tasks from Docs and add them to Board using ServiceNow Otto for CWM

Use the generative AI capabilities of ServiceNow Otto to create tasks from the context of your Docs. From the Doc header, select **Create Tasks** and ServiceNow Otto generates task recommendations for you and walks you through to add them to the required Board in CWM workspace. For more information, see [Generate tasks from Docs in Collaborative Work Management \(CWM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/generate-tasks-cwm-docs-now-assist.md).

-   **[Create a Doc in CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/create-a-doc-in-cwm.md)**  
Store information related to your tasks, reference users and task records, and collaborate in real-time using Docs in Collaborative Work Management workspace.
-   **[Manage pages and subpages in CWM Docs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/manage-pages-and-subpages-in-cwm-docs.md)**  
Flexibly organize information for your teams and work items by creating, duplicating, and deleting pages and subpages within a Doc in Collaborative Work Management \(CWM\) workspace.
-   **[Add images in CWM Docs or download them](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/insert-images-in-cwm-docs.md)**  
Add images to CWM Docs by uploading a file or embedding a URL. You can also download images from a Doc page to use outside Docs.
-   **[Add dynamic data to CWM Docs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/add-dynamic-data-links-in-cwm-docs.md)**  
Add references to application records or fields in CWM Docs to keep documentation current without manual updates. You can add references from any table on your ServiceNow instance you have access to, with no setup or configuration needed.
-   **[Refine content of a Doc page in Collaborative Work Management \(CWM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/summarize-doc-now-assist-cwm.md)**  
Gain insights into the page content by summarizing it or improve content quality by refining it in CWM Docs.
-   **[Generate and improve Docs content with ServiceNow Otto \(CWM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/generate-summarize-and-refine-content-of-docs-with-now-assist.md)**  
Use ServiceNow Otto within your Docs to generate new content, summarize or expand sections, and refine drafts. Avoid starting Docs from scratch, save time, and keep your content relevant.
-   **[Add comments to Docs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/add-comments-to-docs-in-cwm.md)**  
Add a comment to specific text in a Doc to share feedback or start a discussion without modifying the Doc content.
-   **[Manage comments in Docs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/manage-comments-in-cwm-docs.md)**  
Edit, reply to, or delete comments in Docs to maintain relevant discussions and keep your documentation organized.
-   **[Hide or show comment highlights in Docs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/hide-comment-highlights-cwm-docs.md)**  
Toggle comment highlight visibility in Docs to switch between a clean reading view and a markup view.
-   **[Disable comment notifications in Docs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/disable-comment-notifications-cwm.md)**  
Turn off email notifications for comment activities in Docs to manage which comment events you're notified about.
-   **[Duplicate a Doc in CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/duplicate-doc-in-cwm.md)**  
Save time by duplicate an existing Doc to copy all its pages and content without having to copy the information manually in the Collaborative Work Management workspace.
-   **[Export a Doc page in CWM to a PDF file](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/export-a-doc-in-cwm-to-a-pdf-file.md)**  
Use Doc pages offline, and share them with teams or stakeholders outside Collaborative Work Management \(CWM\) by exporting a Doc page as a PDF file.

**Parent Topic:**[Using Collaborative Work Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/using-collaborative-work-management.md)

