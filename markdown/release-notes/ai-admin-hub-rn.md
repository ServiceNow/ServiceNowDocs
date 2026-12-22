---
title: AI Admin Hub release notes
description: With the ServiceNow AI Admin Hub application \(formerly Now Assist Admin Console\) you can activate, manage, and monitor AI skills and capabilities. See the following sections for release notes by version.AI Admin Hub is being prepared for future deprecation and is replaced by AI Admin Center.AI Admin Hub is being prepared for future deprecation and is replaced by AI Admin Center.With the October release, AI Admin Hub provides optional one-step activation for AI skills. You can also work more easily with generated files and interactive views in the ServiceNow Otto panel premium chat. Preview, download, and brand your files, and ask follow-up questions about any part of a response. AI Admin Hub was enhanced and updated in the Brazil release.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/ai-admin-hub-rn.html
release: brazil
topic_type: topic
last_updated: "2026-11-02"
reading_time_minutes: 4
keywords: [AI Admin Center, Now Assist Center, AI, AI setup]
breadcrumb: [AI Experiences release notes, Product release notes]
---

# AI Admin Hub release notes

With the ServiceNow® AI Admin Hub application \(formerly Now Assist Admin Console\) you can activate, manage, and monitor AI skills and capabilities. See the following sections for release notes by version.

## About AI Admin Hub

Starting from the Brazil release, AI Admin Hub is being prepared for future deprecation and replacement by [AI Admin Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-center-landing-page.md).

See the following sections and [AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/platform-now-assist-landing.md) for more information.

**Important:** For Now LLM Service model updates for each release, see [Model provider updates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-llm-model-updates.md).

## Activation and other requirements

-   **Activation information**

    AI Admin Hub is available from the ServiceNow® Store. Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).


**Parent Topic:**[AI Experiences release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/intelligent-experiences-rn-landing.md)

## December 2026

AI Admin Hub is being prepared for future deprecation and is replaced by AI Admin Center.

### What's new

-   **[Manage the disambiguation attribute and default settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/nava-configure-disambiguation-manually.md)**

    Manage disambiguation through the new attribute for ServiceNow Otto panel premium chat. For premium chat, disambiguation is now manageable at the assistant level rather than the instance level. The new **disambiguation\_enabled** attribute, found in the Now Assist Deployment Config Attributes \[sys\_now\_assist\_deployment\_config\_attributes\] table, is configurable per assistant and defaults to on for new premium chat customers. For new enhanced or standard chat customers, disambiguation that is still controlled by the **sn\_aia.type\_2\_disamb** property now defaults to `high`. This property is also automatically set to `high` if you uninstall and reinstall the ServiceNow Otto AI Agents plugin.


### What's deprecated or removed

-   **AI Admin Hub**

    AI Admin Hub is being prepared for deprecation and replacement by [AI Admin Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-center-landing-page.md). Everything you manage here is available in AI Admin Center, plus more tools to manage and get the most from AI. You can continue to use AI Admin Hub for a limited time during the transition.


### Plugin information

-   **Plugins planned for deprecation**

    AI Admin Hub, formerly Now Assist Admin Console \(sn\_nowassist\_admin\): Planned for future deprecation. This plugin's functions are relocated to [AI Admin Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-center-landing-page.md).


## November 2026

AI Admin Hub is being prepared for future deprecation and is replaced by AI Admin Center.

### What's deprecated or removed

-   **AI Admin Hub**

    AI Admin Hub is being prepared for deprecation and replacement by [AI Admin Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-center-landing-page.md). Everything you manage here is available in AI Admin Center, plus more tools to manage and get the most from AI. You can continue to use AI Admin Hub for a limited time during the transition.


### Plugin information

-   **Plugins planned for deprecation**

    AI Admin Hub, formerly Now Assist Admin Console \(sn\_nowassist\_admin\): Planned for future deprecation. This plugin's functions are relocated to [AI Admin Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-center-landing-page.md).


## October 2026

With the October release, AI Admin Hub provides optional one-step activation for AI skills. You can also work more easily with generated files and interactive views in the ServiceNow Otto panel premium chat. Preview, download, and brand your files, and ask follow-up questions about any part of a response.

### What's new

-   **[New features in ServiceNow Otto panel premium chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-panel-premium.md)**

    These features were added to ServiceNow Otto panel premium chat:

    -   Switch between multiple interactive views in a single ServiceNow Otto conversation by using the drop-down selector in the interactive view header. Return to a Knowledge Base article, catalog form, or other content you opened earlier without searching for it again.
    -   Preview files that ServiceNow Otto generates directly in the interactive view, including Microsoft Word, Microsoft PowerPoint, Microsoft Excel, and PDF. Review a file's content before you download it, without leaving the conversation.
    -   Ask a follow-up question about specific content by highlighting text in a ServiceNow Otto response and selecting Ask a follow-up. The highlighted text appears as a quote above the input bar and doesn't carry over when you start or switch to a different conversation.
    -   Download generated files that use plain Microsoft Office templates, with no ServiceNow branding applied. Share or edit downloaded Word, PowerPoint, and Excel files without removing extra formatting first.
    -   Download a generated file directly from the chat by selecting the download icon on the attachment in a ServiceNow Otto response.

### What's changed

-   **[One-step activation of AI skills](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-a-now-assist-skill.md)**

    Activate an AI skill in AI Admin Hub with only one step. This optional activation method can be used for default skills with default settings. For granular or custom configuration, the previous guided setup wizard remains available from Advanced setup. One-step activation isn't available with Next Experience in this release.


## September 2026

AI Admin Hub was enhanced and updated in the Brazil release.

### What's new

-   **[Manage version](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/manage-version.md)**

    Experiment with new models for custom skills as a part of model preview program within AI Admin Hub. The program aims to provide an opportunity for the user to explore and experiment with the new models even before they are generally available.

-   **[ServiceNow Otto panel premium chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-panel-premium.md)**

    Switch between records in ServiceNow Otto panel workspaces without disrupting your workflow or losing conversation context.


