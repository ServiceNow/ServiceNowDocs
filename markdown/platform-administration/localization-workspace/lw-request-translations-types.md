---
title: Request translations in Language Governance Center: Types
description: Add content types to a translation request in Language Governance Center. Your translation request can include multiple types of documents from tables across your instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/localization-workspace/lw-request-translations-types.html
release: brazil
product: Localization Workspace
classification: localization-workspace
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 2
breadcrumb: [Requesting translations in Language Governance Center \(formerly Localization Workspace\), Language Governance Center \(formerly Localization Workspace\), Translation and localization, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Request translations in Language Governance Center: Types

Add content types to a translation request in Language Governance Center. Your translation request can include multiple types of documents from tables across your instance.

## Before you begin

-   Content types correspond to tables. For details about making your content available to Language Governance Center, see [Types of Localizable content in Language Governance Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/localization-workspace/lw-localizable-content.md).
-   Complete the first step in the Translation Request wizard, then proceed to this step. See [Request translations in Language Governance Center: Languages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/localization-workspace/lw-request-translations-langs.md).
-   Roles required: sn\_lw.user. From version 4.1.0, the localization\_requestor role is also required.

## About this task

When you choose content types to include in your request, Language Governance Center retrieves all untranslated or partially translated documents from the tables. Then in the next step of the wizard \(Scope\), the retrieved list is displayed so that you can select or deselect specific documents.

A document may be considered partially translated when its original is updated after it was translated. In such cases it may be possible to synchronize the translated versions to the English original by translating only the new portion of the text.

Items currently in the translation process can't be selected or resubmitted until the current translation finishes.

The following procedure covers step number two in the Translation Request wizard.

## Procedure

1.  Complete the first step in the Translation request wizard \(Languages\), then proceed to **Types**.\[Omitted image "lw-request-translations-types1.png"\] Alt text: The Types step in the Translation Request wizard in Localization Workspace, with the Knowledge type highlighted. There are four steps in the wizard. Types is step number two.

2.  Choose the content types you want to translate by selecting the appropriate check boxes.

    **Note:** Content types that are not selectable may require table or role permissions. Ask your administrator to enable access. For more information see [Types of Localizable content in Language Governance Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/localization-workspace/lw-localizable-content.md).

3.  Select **Save**.

    A saved translation request has a status of `Draft` in the **My Requests** list on the Home screen.

4.  Select the **Next** button to advance to the Scope step of translation request creation.


## What to do next

Advance to the third step in the wizard, **Scope**, where you can select specific documents for inclusion.

