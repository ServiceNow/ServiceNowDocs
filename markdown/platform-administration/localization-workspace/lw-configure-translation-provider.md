---
title: Configure a language provider
description: Set up language providers as part of configuring Language Governance Center. For each target language you can configure multiple providers with their pricing.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/localization-workspace/lw-configure-translation-provider.html
release: brazil
product: Localization Workspace
classification: localization-workspace
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 5
breadcrumb: [Language setup in Language Governance Center \(formerly Localization Workspace\), Configuring Localization Workspace, Language Governance Center \(formerly Localization Workspace\), Translation and localization, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Configure a language provider

Set up language providers as part of configuring Language Governance Center. For each target language you can configure multiple providers with their pricing.

## Before you begin

-   Install at least one target non-English [language](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/system-localization/exploring-system-localization.md) on your instance.
-   Configure at least one [Translation Management System](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/localization-framework/tms-configuration.md) \(TMS\) in Localization Framework, or one [machine translator configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/dynamic-translation/integration-with-other-translation-services.md) in Dynamic Translation. From version 2.0.2, you can access these tables in [Configuration Hub in Language Governance Center \(formerly Localization Workspace\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/localization-workspace/lw-configuration-hub.md)
-   Role required: localization\_admin. The sn\_lw.user role can view the language providers but can't create any.

## About this task

In Language Governance Center, a language provider is a record that combines:

-   a third-party service provider \(such as a TMS or machine translation API\)
-   a target language
-   a rate per unit \(the price your third-party service provider charges per word or character translated\)

The language provider record provides granular control over the execution of each task in your translation project, and supports the possibility of more than one service provider per target language.

This record also enables the calculation of the informational cost estimate.\[Omitted image "lw-configure-translation-provider1.png"\] Alt text: The modal for Add new translation provider in Language Governance Center.

**Note:**

-   From version 3.0.0, a Guided Tour is available to assist localization admins with the setup of a language provider. Access the guided tour by selecting the Help Center icon \[Omitted image "Banner\_HelpIcon.png"\]on the [Home](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/localization-workspace/lw-status-synchronization.md) screen.
-   From version 4.1.0, banner notifications in the product UI provide guidance when setting up language providers.

## Procedure

1.  Navigate to **All** &gt; **Language Governance Center** &gt; **Language setup** &gt; **Language Provider**.

2.  Select **New**.

3.  In the **Add a new language provider** window, enter the following information.

<table id="choicetable_az3_wjw_bfc"><thead><tr><th align="left" id="d258640e211">

Field

</th><th align="left" id="d258640e214">

Value

</th></tr></thead><tbody><tr><td id="d258640e220">

**Label**

</td><td>

Enter a descriptive name. This label is displayed in the **Language Providers** list.

</td></tr><tr><td id="d258640e232">

**Language**

</td><td>

Enter a language. You can search from among the languages you have configured on the instance.

</td></tr><tr><td id="d258640e241">

**Provider Type**

</td><td>

From the list, choose TMS \(Translation Management System\) or MT \(Machine Translation\). These provider types are available after you preconfigure them on your instance.

</td></tr><tr><td id="d258640e250">

**Rate**

</td><td>

Enter the base rate charged by your third-party service provider per word or character, without any volume discounts or overages. For more information see [Request translations in Language Governance Center: Estimate and Due Date](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/localization-workspace/lw-estimate.md).You can choose a currency that is not in your user preferences. However, the informational cost estimate is displayed in the currency of the translation requester's user session.

This rate is used to calculate the informational cost estimate.

**Note:** When displayed on the Home page of Language Governance Center, the **Cost** uses a rate that is rounded up to the decimal place that is set in your **Display Value Currency** field. However, the calculation of the informational cost estimate for a translation request uses the actual rate that you have configured in Language Governance Center. The calculation does not use the currency's display value. For more information, see [Identify the FX Currency field and its display parameters](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/currency-administration/fx-currency-display-parameters.md).

</td></tr><tr><td id="d258640e292">

**TMS \(or MT\) Configuration**

</td><td>

This field is dependent on your selection for **Provider Type**. Select from available providers that you have configured.For example, if you selected TMS as the Provider Type, and you have configured the XTM third-party provider, then **XTM** is available in the list.

</td></tr><tr><td id="d258640e309">

**Unit**

</td><td>

The Unit count multiplied by the Rate equals the informational cost estimate. Choose from **Word** or **Character**, according to the billing policy of your third-party service provider.The term Character in Language Governance Center corresponds to Unicode code point, which is the unit commonly used by machine translation service providers.

Check your service provider's documentation to confirm the unit used for pricing. For details about the pricing of Google Cloud Translator Service, see [https://cloud.google.com/translate/pricing](https://cloud.google.com/translate/pricing). For details about Microsoft Azure Translator, see [https://azure.microsoft.com/en-us/pricing/details/cognitive-services/translator/](https://azure.microsoft.com/en-us/pricing/details/cognitive-services/translator/).

</td></tr><tr><td id="d258640e347">

**Default provider for this language**

</td><td>

\(Optional\) Select this check box to set this provider as the default for this language in Language Governance Center.**Note:** The default provider in Language Governance Center is not related to the default translator in Dynamic Translation.

</td></tr></tbody>
</table>4.  Select **Add**.


## What to do next

With the localization\_admin role, edit an existing record as follows \(the sn\_lw.user role can view a record but not edit\).

1.  Navigate to **All** &gt; **Language Governance Center** &gt; **Language setup** &gt; **Language Provider** tab.
2.  Select the record's Label in the **Language Providers** list.\[Omitted image "lw-configure-translation-provider2.png"\] Alt text: The list view of the Language Providers table, highlighting the value in the Label column for an example row.
3.  The **Edit language provider** window opens. Modify any values.
4.  Save the record by selecting **Update**.

To delete a provider, select the check box next to its label, then select the **Delete** button.

**Note:** Updates to a provider are not applied to any translation requests currently in progress.

After you have configured individual language providers, you can optionally define Language Groups. Your users save time when creating translation requests by selecting a group rather than adding each language individually. For more information see [Configure language groups](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/localization-workspace/lw-configure-language-groups.md).

**Parent Topic:**[Language setup in Language Governance Center \(formerly Localization Workspace\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/localization-workspace/lw-language-setup.md)

