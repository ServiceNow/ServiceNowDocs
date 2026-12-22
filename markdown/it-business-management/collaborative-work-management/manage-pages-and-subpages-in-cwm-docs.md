---
title: Manage pages and subpages in CWM Docs
description: Flexibly organize information for your teams and work items by creating, duplicating, and deleting pages and subpages within a Doc in Collaborative Work Management \(CWM\) workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/collaborative-work-management/manage-pages-and-subpages-in-cwm-docs.html
release: brazil
product: Collaborative Work Management
classification: collaborative-work-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Collaborate with Docs, Use, Collaborative Work Management \(CWM\), Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Manage pages and subpages in CWM Docs

Flexibly organize information for your teams and work items by creating, duplicating, and deleting pages and subpages within a Doc in Collaborative Work Management \(CWM\) workspace.

## Before you begin

[Create a Doc in CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/collaborative-work-management/create-a-doc-in-cwm.md)

Role required: sn\_cwm.cwm\_user

## About this task

When you open a Doc, the **Pages** panel on the left lists the Doc's pages and subpages as a tree. To find a page, search in the panel. Select a page to open it in the editor on the right. To hide or show the **Pages** panel, select the Hide/Show sidebar icon in the Doc header. If a Doc has no pages when you open it and you can edit the Doc, a first page is created automatically.

## Procedure

1.  Navigate to **Workspaces** &gt; **Collaborative Work Management**.

2.  From the Spaces menu, navigate to the Space where your Doc is located and open it.

    \[Omitted image "cwm-spaces-navigation-doc.png"\] Alt text: Spaces menu in CWM.

3.  Create a blank page or start with a predefined template.

    -   For a blank page, select **Create page**.
    -   To create from templates:
        1.  Select **Create page from template**.

            \[Omitted image "eap-doc-create-from-template.png"\] Alt text: Create Page from template

        2.  From a template card that you want to use, select **Use**.

            \[Omitted image "eap-doc-templates-list.png"\] Alt text: Doc templates list.

    The new page is created and added to your Doc, after the existing pages at the same level. A blank page is titled **Untitled**. A page created from a template takes the template's name.

4.  To create a subpage, select the **Page Actions** menu \(\[Omitted image "eap-doc-page-actions-icon.png"\] Alt text: Page Actions icon.\) and select **Create subpage**.

    \[Omitted image "eap-doc-create-subpage.png"\] Alt text: Create subpage for a Doc in CWM.

    The new subpage is titled **Untitled**.

5.  To duplicate a page or a subpage, select the **Page Actions** menu \(\[Omitted image "eap-doc-page-actions-icon.png"\] Alt text: Page Actions icon.\) and select **Duplicate page**.

    The copy is added at the same level as the original page, with the same content. Its title is the original title followed by the word copy, for example, Project plan copy. Comments and subpages aren't copied.

6.  To change the order of pages, in the **Pages** panel, drag a page and drop it above or below another page.

    The page moves to the same level as the page that you drop it next to. Hence, you can also use drag and drop to move a page to a different level. The page's subpages move with it.

7.  To delete a page or a subpage, select the **Page Actions** menu \(\[Omitted image "eap-doc-page-actions-icon.png"\] Alt text: Page Actions icon.\) and select **Delete**.

    Deleting a page also deletes all its subpages. You can't undo the deletion.

    Only a user with Editor or Owner access to the Space can delete Doc pages. If there's only one page left in the Doc, it can't be deleted by any user.


**Parent Topic:**[Collaborative documentation using CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/collaborative-work-management/cwm-docs.md)

