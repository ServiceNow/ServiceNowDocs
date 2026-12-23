---
title: Exploring ServiceNow Otto for Software Asset Management \(SAM\)
description: With the ServiceNow Otto for Software Asset Management \(SAM\) application, Software Asset Management managers can use generative AI capabilities for tasks such as generating compliance summaries, optimization recommendations, and automating SaaS user resolution.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/it-asset-management/now-assist-for-software-asset-management-sam/exploring-now-assist-sam.html
release: zurich
product: Now Assist for Software Asset Management \(SAM\)
classification: now-assist-for-software-asset-management-sam
topic_type: concept
last_updated: "2025-07-31"
reading_time_minutes: 6
breadcrumb: [ServiceNow Otto for Software Asset Management \(SAM\), Software Asset Management, IT Asset Management]
---

# Exploring ServiceNow Otto for Software Asset Management \(SAM\)

With the ServiceNow Otto for Software Asset Management \(SAM\) application, Software Asset Management managers can use generative AI capabilities for tasks such as generating compliance summaries, optimization recommendations, and automating SaaS user resolution.

## ServiceNow Otto for SAM overview

The following generative AI capabilities are available:

-   Generate detailed publisher and product summaries to enhance software estate visibility and streamline compliance evaluation.
-   Generate recommended actions to manage software license compliance and optimize licensing spend.
-   Generate user resolution rules to ensure accurate mapping of incoming subscription data to SAM users.
-   Create entitlements by extracting information from software contracts, thereby reducing manual effort.

The generative AI skills can be used only by the sam\_user role and the sam\_admin role.

Customizations to In-product display roles for accessing generative AI skills are preserved. For example, if you added an alternative role such as the sam\_admin role instead of the default sam\_user role, the sam\_admin role will retain access, while the sam\_user role will lose access, as per the custom configuration.

The sam\_user role also contains the Otto Admin User \(sn\_nowassist\_admin.user\) role. This provides the sam\_user role read-only access to the Otto Admin to view the generative AI skills.

You can use Now LLM Service, Azure OpenAI, Google Gemini or Anthropic Claude as the AI model provider for all generative AI skills and AI agents. Use the Configuration Controls in [Super Intelligence Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/intelligent-experiences/aict-landing.md) to define which options are available, then set the skill-level preferences in the [AI Admin Hub console](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/intelligent-experiences/manage-large-language-models.md). For more information, see [Large language models on the ServiceNow AI Platform®](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/intelligent-experiences/exploring-large-language-models.md).

Domain separation is supported in ServiceNow Otto for Software Asset Management \(SAM\). For details, see [Domain separation in the AI Admin Hub console](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/intelligent-experiences/domain-separation-in-the-now-assist-admin-console.md).

## ServiceNow Otto for SAM skills

The ServiceNow Otto for SAM application includes generative AI that provides your Software Asset Management managers with an AI-based summary of products and publishers within your organization's software estate.

Additionally, you also get AI-powered recommended actions that help you to mitigate license compliance risk.

-   **Publisher compliance summarization**

    Provides insights into publisher summaries, focusing on software deployment, license compliance, optimizations, and configuration health. The streamlined process highlights critical information about your software assets, making it easier for you to manage licenses and ensure compliance with publisher contracts.

    \[Omitted image "now-assist-summarization.png"\] Alt text: Microsoft compliance summary.

-   **Product compliance summarization**

    Provides insights into specific product summaries for publishers, focusing on software deployment, license compliance, optimization, and issues.

    \[Omitted image "now-assist-sam-product-summary.png"\] Alt text: SQL Server product summarization

-   **Recommended actions**

    Provides a list of recommended actions that you can perform to fix any configuration, maintenance, and optimization related issues to manage software license compliance and optimize licensing spend.

    \[Omitted image "now-assist-sam-recommended-actions.png"\] Alt text: List of recommended actions for a product

-   **SaaS user resolution**

    Use generative AI to automatically analyze incoming SaaS subscription data and generate user resolution rules to map User Principal Names to corresponding user records within the Software Asset Management application.

    **Note:** To effectively use the SaaS user resolution generative skill, ensure that you have the latest compatible versions of both the Software Asset Management plugin and the Software Asset Management - SaaS License Management plugin.

    Activating the SaaS user resolution skill initiates the user resolution process. As part of the process, the **Download subscriptions** scheduled job runs on its configured schedule, daily or weekly, based on your SaaS subscription. When the **Download subscriptions** job completes successfully, the **SAM - Generate user resolution rule** scheduled job triggers, creating a user resolution rule for the relevant SaaS integration profile and resolving all associated users.

-   **Contract entitlement data extraction**

    Use generative AI to provide a streamlined and automated process for extracting licensing data from contracts and generating software entitlements, enhancing productivity and accuracy.

    DocIntel, a ServiceNow tool, is used to extract information from contracts. After data has been extracted from Docintel, a synchronous call is made to the prediction server to predict the product, publisher, and edition based on the product description for each entitlement. The Software Asset Management application performs post processing on the fields extracted from DocIntel to map to the supported values for different entitlement fields.

    **Note:** For more information on DocIntel, see [Document Intelligence documentation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/intelligent-experiences/document-intelligence-landing.md).

    DocIntel is an intuitive and flexible application for dynamic businesses with highly variable document processing needs that change over time. DocIntel processes PDFs and images. Following are the image size and page count limits:

    -   10 MB per attachment
    -   10 pages for images \(JPG, JPEG, or PNG\) and 25 pages for PDFs
    **Note:** DocIntel won’t process images or PDFs that exceed the recommended limits. For example, if you upload a PDF consisting of 26 pages, only 25 pages are processed. Similarly, if you upload 11 pages for images, only 10 pages are processed.

    Each document is processed as a separate document task tied to a record in the ITAM Contract Import \[itam\_contract\_import\] table. The document task can be created from a new file uploaded directly or from an existing attachment on the contract record.

    Once the document is uploaded to DocIntel, a flow designer flow is executed to retrieve the values from the document and populate the ITAM Contract Import \[itam\_contract\_import\] table.

    For extracting entitlements from contracts, you can opt in to participate in the Software Asset Management Content Service. The Software Asset Management Content Service is an IT Asset Management shared service that provides users with continual software recognition improvements. For additional details, see [Software Asset Management Content Service](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-asset-management/software-asset-management/c_SAMContentService.md).

-   **Error log summarization and Error resolution recommendation**

    Generates error messages and detailed guidance to troubleshoot runtime job failures for SaaS integrations.

-   **Resolve entitlement import errors by using ServiceNow Otto for Software Asset Management \(SAM\)**

    Streamline the entitlement import process by resolving import errors, for a faster import process and improved data accuracy.

-   **Spend transaction software classification**

    Classifies imported spend transactions to identify software purchases, and derives the raw publisher and raw product from fields such as description, vendor name, and GL account.

-   **Spend transaction software normalization**

    Normalizes the raw publisher and raw product from software transactions by matching them to existing publisher and product records in Software Asset Management Content Library.

-   **Software normalization**

    Helps you identify standardized publisher and product value from your discovered software data. This skill uses large language model \(LLM\)-driven knowledge to standardize raw, incomplete, or unrecognized publisher and product values submitted during entitlement import.

-   **Product match reviewer**

    Helps you confirm the correct product by analyzing search results and matching them to a predicted product name. The Product match reviewer skill is triggered after the Software normalization skill only when the Software normalization skill can’t find the correct product match.

-   **Publisher Search Tags Generation**

    Generates search tags for software publishers: normalized aliases \(acronyms, tickers, rebrands, acquisitions\) and distinctive keywords. These tags help match a publisher to its correct entry in the Content Library.

-   **Publisher Match Review**

    Reviews candidate publisher matches from the SAM Content Library and determines whether each of them is a match or not against the source publisher, with reasoning.

-   **Product Search Tags Generation**

    Generates search tags for software products: normalized aliases \(acronyms, short forms, renamed products\) and distinctive keywords. These tags help match a product to its correct entry in the SAM Content Library.

-   **Product Match Review**

    Reviews candidate product matches from the SAM Content Library and determines whether each of them is a match or not against the source product, with reasoning.

-   **Product Resolution**

    Selects the correct product for a given source product from a list of candidate SAM Content Library products.

    **Note:** The skill runs only when multiple products from SAM Content Library matches with the candidate product.


-   **[Supporting information for ServiceNow Otto for Software Asset Management \(SAM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-asset-management/now-assist-for-software-asset-management-sam/supporting-information-now-assist-sam.md)**  
Get a quick overview of the important information that is related to the ServiceNow Otto for Software Asset Management \(SAM\) application.

**Parent Topic:**[ServiceNow Otto for Software Asset Management \(SAM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-asset-management/now-assist-for-software-asset-management-sam/now-assist-sam.md)

