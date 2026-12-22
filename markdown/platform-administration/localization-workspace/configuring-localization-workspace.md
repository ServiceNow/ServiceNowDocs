---
title: Configuring Localization Workspace
description: Before using Language Governance Center, configure prerequisites, dependencies, and translation service providers.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/platform-administration/localization-workspace/configuring-localization-workspace.html
release: australia
product: Localization Workspace
classification: localization-workspace
topic_type: concept
last_updated: "2026-05-19"
reading_time_minutes: 6
breadcrumb: [Language Governance Center \(formerly Localization Workspace\), Translation and localization, Configure core features, Administer the ServiceNow AI Platform]
---

# Configuring Localization Workspace

Before using Language Governance Center, configure prerequisites, dependencies, and translation service providers.

## Configuration overview

Language Governance Center builds on the functionality of other ServiceNow AI Platform applications related to localization. These applications are activated with Language Governance Center if they are not already installed. You must complete the configuration of these applications before configuring Language Governance Center.

**Note:** From version 2.0.2, the Language Governance Center interface provides two [Guided Setups](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-user-interface/guided-setup.md) to lead admins through the process of configuration, as follows.

-   With the admin role, navigate to **Language Governance Center** &gt; **Localization Framework Guided Setup** for the prerequisite application.
-   Next, navigate to **Language Governance Center** &gt; **Language Governance Center Guided Setup**.

After the initial setup, admins can make adjustments to configurations by using the [Configuration Hub in Language Governance Center \(formerly Localization Workspace\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-workspace/lw-configuration-hub.md).

1.  [Install Language Governance Center \(formerly Localization Workspace\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-workspace/install-localization-workspace.md).

    You can install the application \(sn\_lw\) if you have the admin role. The application installs related applications and plugins if they are not already installed. Check your entitlements to determine whether you have access to Language Governance Center.

2.  Configure prerequisites as needed.

    From the Zurich release, access to the Settings table \[sn\_lf\_setting\] is configured by default. However, in the Yokohama release, you must confirm access to the Settings table \[sn\_lf\_setting\]. The admin role is required for this step. See [Confirm access to Settings table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-workspace/lw-confirm-access-settings-table.md).

3.  Configure dependencies.
    -   [Internationalization \(i18n\) and language plugins](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/system-localization/exploring-system-localization.md): Install language plugins as part of System Localization. Choose your instance's languages according to your business requirements.
    -   [Localization Framework:](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-framework/exploring-localization-framework.md) Configure Localization Framework as follows.

        Assign roles. Language Governance Center uses roles from Localization Framework, along with roles specific to Language Governance Center.

        1.  Add Localization Framework roles as needed. See [Localization Framework Roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-framework/roles-localization-framework.md).
        2.  Add the Language Governance Center user role sn\_lw.user. This role is required for all users in Language Governance Center.
        3.  Add the Terminology Manager \(sn\_lw.terminology\) role for working with glossaries in [Language Asset Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-workspace/lw-language-asset-management.md).
        Create at least one group in the Groups \[sys\_user\_group\] table and add roles to the group, then assign your localization users to the appropriate group.

        Configure artifacts. See [Artifact configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-framework/framework-configuration.md).

        **Note:** The role sn\_cd.content\_admin is required to see Content Publishing items from Language Governance Center. If your users need to request translations for Content Publishing material, add sn\_cd.content\_admin to the appropriate group.

        The sn\_cd.content\_admin role is different from the content\_admin role. From version 3.0.0, the sn\_lw.user role contains the content\_admin role.

        Configure settings, including for the workflows of translation tasks. See [Localization Framework settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-framework/localization-settings.md). Also on the Localization Framework settings table \(sn\_lf\_settings\), in the **Project Preferences** tab, ensure that check boxes are set as follows.

        -   **Enable projects**: Selected.
        -   **Enable auto creation**: Cleared \(unselected\).
        Configure a Translation Management System if your organization uses one. See [Translation Management System configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-framework/tms-configuration.md).

    -   [Dynamic Translation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/dynamic-translation/dynamic-translation-overview.md): If you use machine translation to fulfill translation requests, configure Dynamic Translation, including setting up a translator configuration. See [Integration with other translation services](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/dynamic-translation/integration-with-other-translation-services.md).
4.  Configure custom artifacts, if you plan to use your own artifacts in Language Governance Center. See [Create and configure a custom artifact](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-framework/create-configure-custom-artifact.md).

    Set cross-scope access privileges for your artifacts. For more information see [Cross-scope privileges for Language Governance Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-workspace/lw-cross-scope-privilege.md).

    Set Restricted Caller Access for Language Governance Center to enable access to artifact resources, if needed. The admin role is required for this step. See [Restricted Caller Access for Language Governance Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-workspace/lw-restricted-caller-access.md).

5.  [Configure languages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-workspace/lw-language-setup.md) in Language Governance Center. Language providers in Language Governance Center are different from translator configurations in Dynamic Translation.

    **Note:** From version 3.0.0, two guided tours are available. One guided tour assists with configuring a language provider, accessible to users with the Localization administrator role \(localization\_admin\). The other guided tour assists with configuring language groups, and is accessible to the Localization administrator role and the Localization requester role \(localization\_requestor\). Find the guided tours by selecting the Help Center icon \[Omitted image "Banner\_HelpIcon.png"\] on the Language Governance Center Home screen.

    \[Omitted image "lw-guidedtours-langs-helpcenter-a.png"\] Alt text: Guided Tours for setting up language providers and groups are accessed from the Help Center icon on the Home screen of Localization Workspace. Availability depends on role.

6.  Optionally provide glossaries in [Language Asset Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-workspace/lw-language-asset-management.md).

\[Omitted image "configuring-localization-workspace1.png"\] Alt text: Language setup in Localization Workspace, opened to display the Language Providers list.

-   **[Install Language Governance Center \(formerly Localization Workspace\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-workspace/install-localization-workspace.md)**  
You can install the Language Governance Center application \(sn\_lw\) if you have the admin role. The application installs related ServiceNow® Store applications and plugins if they are not already installed. Demo data isn't available.
-   **[Confirm access to Settings table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-workspace/lw-confirm-access-settings-table.md)**  
As part of the configuration for Language Governance Center, confirm access to the Settings table of Localization Framework.
-   **[Cross-scope privileges for Language Governance Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-workspace/lw-cross-scope-privilege.md)**  
After you create custom translation artifacts, set cross-scope privileges so that your artifacts can be accessed from Language Governance Center \(formerly Localization Workspace\).
-   **[Restricted Caller Access for Language Governance Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-workspace/lw-restricted-caller-access.md)**  
Give Language Governance Center \(formerly Localization Workspace\) access to your content by setting Restricted Caller Access privileges. Setting these privileges is required only when target tables or scripts are restricted.
-   **[Configuration Hub in Language Governance Center \(formerly Localization Workspace\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-workspace/lw-configuration-hub.md)**  
Configuration Hub provides centralized access to the tables and properties often used by admins. You can update the tables and properties of dependent applications such as Localization Framework without leaving the Language Governance Center interface.
-   **[Language Asset Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-workspace/lw-language-asset-management.md)**  
Enhance localization in your instance with Language Asset Management in Language Governance Center. You can upload glossaries to Language Asset Management for editing and storage.
-   **[Language setup in Language Governance Center \(formerly Localization Workspace\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-workspace/lw-language-setup.md)**  
Language setup enables you to flexibly configure target languages and their third-party translation service providers. When your users create translation requests, they can select the languages and providers you have configured.
-   **[Creating email notifications for Language Governance Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/localization-workspace/lw-email-notifications.md)**  
As an admin, you can set up email notifications for events in Language Governance Center.

**Parent Topic:**[ServiceNow AI Platform translation and localization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/system-localization/translation-and-localization.md)

