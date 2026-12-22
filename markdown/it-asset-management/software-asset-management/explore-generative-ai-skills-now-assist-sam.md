---
title: Generative AI skills in ServiceNow Otto for Software Asset Management \(SAM\)
description: ServiceNow Otto for Software Asset Management \(SAM\) includes generative AI capabilities that help ServiceNow Otto for SAM managers streamline daily workflows, gain real-time insights, and automate repetitive tasks throughout the software asset lifecycle.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/software-asset-management/explore-generative-ai-skills-now-assist-sam.html
release: brazil
product: Software Asset Management
classification: software-asset-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 6
keywords: [ServiceNow Otto for Software Asset Management, software asset management, generative AI skills, Spend transaction software classification skill, Spend transaction software normalization skill]
breadcrumb: [AI in Software Asset Management, Exploring Software Asset Management, Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Generative AI skills in ServiceNow Otto for Software Asset Management \(SAM\)

ServiceNow Otto for Software Asset Management \(SAM\) includes generative AI capabilities that help ServiceNow Otto for SAM managers streamline daily workflows, gain real-time insights, and automate repetitive tasks throughout the software asset lifecycle.

ServiceNow Otto for Software Asset Management \(SAM\) generative AI skills help ServiceNow Otto for SAM managers to achieve the following:

-   Generate actionable recommendations to improve software license compliance and reduce licensing spend.
-   Automate insights and summaries to eliminate manual analysis, and extract meta data from a uploaded document.
-   Cut time spent on routine administrative and error-resolution tasks, resulting in faster decision-making without manual work on repetitive activities.
-   Classify imported spend transactions to identify software purchases and match them to existing publisher and product records in Software Asset Management Content Library for accurate spend reporting.

The following table describes the key generative AI skills available in ServiceNow Otto for SAM.

**Note:** For new installations of ServiceNow Otto for SAM version 14.0.0 \(Australia Patch 10, Brazil Patch 4\), all AI skills are now deactivated by default. An administrator must activate them before use. To activate them, see [Activate an AI skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-lux-activate-ai-skill.md). Existing users upgrading from an earlier version retain their existing activation settings.

<table id="table_x5k_113_tjc"><thead><tr><th>

Generative AI skill name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

[Publisher compliance summarization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/summarize-publisher-compliance-now-assist-sam.md)

</td><td>

Generates a comprehensive summary for a publisher that covers software deployment, license compliance, configuration health, and optimization.

</td></tr><tr><td>

[Product compliance summarization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/summarize-product-compliance-now-assist-sam.md)

</td><td>

Generates a comprehensive summary for a product that covers software deployment, license compliance, optimization, and issues.

</td></tr><tr><td>

[Recommended actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/recommended-actions-now-assist-sam.md)

</td><td>

Generates recommended actions to manage software license compliance and optimize licensing spend.

</td></tr><tr><td>

[Error log summarization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/troubleshooting-saas-now-assist-sam.md)

</td><td rowspan="2">

Generates error messages and detailed guidance to troubleshoot runtime job failures for SaaS integrations.

</td></tr><tr><td>

[Error resolution recommendation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/troubleshooting-saas-now-assist-sam.md)

</td></tr><tr><td>

[SaaS user resolution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/automate-userresolution-saas-now-assist-sam.md)

</td><td>

Generates user resolution rules for accurate mapping of incoming SaaS subscription data to SAM users.

</td></tr><tr><td>

[Contract entitlement data extraction](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/extract-entitlements-from-contracts-now-assist-sam.md)

</td><td>

Creates entitlements by extracting information from software contracts where the contract model is a software license.

</td></tr><tr><td>

[Resolve entitlement import errors by using ServiceNow Otto for Software Asset Management \(SAM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/resolve-entitlement-import-error.md)

</td><td>

Streamline the entitlement import process by resolving import errors, for a faster import process and improved data accuracy.

</td></tr><tr><td>

[Spend transaction software classification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/classify-normalize-software-spend-transactions.md)

</td><td>

Classifies imported spend transactions to identify software purchases, and derives the raw publisher and raw product from fields such as description, vendor name, and GL account.

</td></tr><tr><td>

[Spend transaction software normalization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/classify-normalize-software-spend-transactions.md)

</td><td>

Normalizes the raw publisher and raw product from software transactions by matching them to existing publisher and product records in Software Asset Management Content Library.

</td></tr><tr><td>

[Software normalization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/resolve-entitlement-import-error.md)

</td><td>

Helps you identify standardized publisher and product value from your discovered software data. This skill uses large language model \(LLM\)-driven knowledge to standardize raw, incomplete, or unrecognized publisher and product values submitted during entitlement import.

</td></tr><tr><td>

[Product match reviewer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/resolve-entitlement-import-error.md)

</td><td>

Helps you confirm the correct product by analyzing search results and matching them to a predicted product name. The Product match reviewer skill is triggered after the Software normalization skill only when the Software normalization skill can’t find the correct product match.

</td></tr><tr><td>

[Publisher Search Tags Generation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/resolve-entitlement-import-error.md)

</td><td>

Generates search tags for software publishers: normalized aliases \(acronyms, tickers, rebrands, acquisitions\) and distinctive keywords. These tags help match a publisher to its correct entry in the Content Library.

</td></tr><tr><td>

[Publisher Match Review](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/resolve-entitlement-import-error.md)P

</td><td>

Reviews candidate publisher matches from the SAM Content Library and determines whether each of them is a match or not against the source publisher, with reasoning.

</td></tr><tr><td>

[Product Search Tags Generation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/resolve-entitlement-import-error.md)

</td><td>

Generates search tags for software products: normalized aliases \(acronyms, short forms, renamed products\) and distinctive keywords. These tags help match a product to its correct entry in the SAM Content Library.

</td></tr><tr><td>

[Product Match Review](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/resolve-entitlement-import-error.md)

</td><td>

Reviews candidate product matches from the SAM Content Library and determines whether each of them is a match or not against the source product, with reasoning.

</td></tr><tr><td>

[Product Resolution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/resolve-entitlement-import-error.md)

</td><td>

Selects the correct product for a given source product from a list of candidate SAM Content Library products.**Note:** The skill runs only when multiple products from SAM Content Library matches with the candidate product.

</td></tr></tbody>
</table>For new installations of ServiceNow Otto for SAM version 14.0.0 \(Australia Patch 10, Brazil Patch 4\), all AI skills are now deactivated by default. An administrator must activate them before use. To activate them, see Activate an AI Skill.

**Note:** Existing users upgrading from an earlier version retain their existing activation settings.

The generative AI skills are available to the sam\_user and the sam\_admin roles.

Custom role configurations for accessing generative AI skills are preserved. For example, you might add the alternative sam\_admin role instead of the default sam\_user role. In that case, the custom configuration lets sam\_admin retain access while sam\_user loses access.

The sam\_user role includes the Otto Admin User \(sn\_nowassist\_admin.user\) role. The sam\_user role has read-only access to the Otto Admin to view the generative AI skills.

**Parent Topic:**[AI in Software Asset Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/exploring-now-assist-sam.md)

