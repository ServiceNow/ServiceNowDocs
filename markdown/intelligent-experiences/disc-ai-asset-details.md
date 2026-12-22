---
title: Managing AI asset details
description: Confirm what an AI asset is, who owns it, how it operates, and what other assets depend on it before approving a change, investigating a score, or responding to an audit question.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/disc-ai-asset-details.html
release: brazil
topic_type: concept
last_updated: "2026-12-02"
reading_time_minutes: 7
keywords: [AI asset, asset record, asset details, asset relationship map, use and purpose, asset ownership]
breadcrumb: [Working with AI asset records, Discover and manage AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Managing AI asset details

Confirm what an AI asset is, who owns it, how it operates, and what other assets depend on it before approving a change, investigating a score, or responding to an audit question.

An AI asset record stores the metadata, operating characteristics, related assets, and supporting documents that describe how the asset is built, owned, and used. The **Details** tab consolidates this information so that asset owners can keep the record current and AI stewards can reference it during reviews and audits.

The **Details** tab is available for both managed and unmanaged assets. For an unmanaged asset, it is the main place on the record to review and edit this information, and is the starting point for review or onboarding. The **Overview** tab also shows a summary in its **Key details** and **Use &amp; purpose** cards. If no risk classification is set, the **Use &amp; purpose** card on the **Overview** tab prompts you to set one.

## AI asset details

Use the **Details** section to confirm and maintain the administrative metadata that identifies an AI asset, shows where it came from, and clarifies who is accountable for it. Asset owners reference these values to keep the record current. AI stewards reference them during reviews and audits. The asset tag contains the unique ID assigned to every asset. Each asset tag consists of a type prefix followed by a 20-digit number.

Use the **Provider**, **Vendor**, and **Source system** fields to tell who built an asset, who supplies it, and where it was discovered or imported from.

-   **Provider**

    The organization that built the asset.Assets that ServiceNow builds show Service-now.com. AI agents that your organization builds on your instance show your company name. For assets that a connector discovers on another platform, the connector sets the provider.

-   **Vendor**

    The company that the asset was purchased from. AI agents that run on your instance show ServiceNow as the vendor, including agents that your organization builds. For assets that a connector discovers on another platform, the vendor is that platform's company, such as Google or Databricks.

-   **Source system**

    The platform or instance that the asset came from. For assets that a connector discovers, this is the connector's platform, such as Google Vertex AI or Databricks. For assets that you import from another instance by using multi-instance management, this is the name of that instance. Assets that are created on your instance don't show a source system. For details about multi-instance management, see [Multi-instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-multi-instance.md).


For example, an AI agent that your organization builds shows your company as the provider and ServiceNow as the vendor, and has no source system.

The **Managed by** field identifies the asset owner who keeps the record accurate and receives lifecycle tasks. To update any of these values, edit them on the asset record.

## Use and purpose

Use the **Use &amp; purpose** section to capture how an AI system operates and what outcome it produces. AI stewards reference these values to classify risk and set appropriate guardrails. Asset owners reference them when responding to audit or regulatory questions about how the asset behaves. When this section is populated when a record is first created, whether for a managed or unmanaged asset, the system uses it to assign the asset an initial risk rating automatically.

For example, the **System autonomy level** field records how independently the asset acts, with values that range from **Assistive \(AI suggests\)** at one end to **Fully Automated Execution** at the other. The **Intended outcome of the AI system** field records what business outcome the asset produces, with values such as **Efficiency Boost**, **Decision Guidance**, and **Automation of Tasks**. Together, these values give reviewers context to classify the asset and identify the controls that apply to it. Other fields in the section capture how end users interact with the asset, the level of human involvement in its workflow, and free-text descriptions of the data it uses and the people it affects.

To update **Use &amp; purpose** values, see [Update the use and purpose of an AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-asset-update-use-purpose.md).

## Asset relationship map

An AI asset can depend on other AI assets. For example, an AI system can use AI models, prompts, and datasets; can invoke other AI systems; and can be associated with one or more business applications. Use the asset relationship map to see these connections, assess the impact of a planned change, and navigate to a related asset's record.

Business application connections require the Enterprise Architecture for AICT plugin, which installs automatically with Super Intelligence Control Tower Core at the required version. For upgrade-order considerations, see [Enterprise Architecture for AICT plugin installation and upgrade considerations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-ea-common-upgrade-considerations.md).

\[Omitted image "disc-asset-relationship-map.png"\] Alt text: The asset relationship provides a visual depiction of everything related to the current AI asset.

For step-by-step guidance, see [Trace the relationships between AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-asset-trace-relationships.md).

To add or remove related assets, see [Add or remove related AI assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-asset-add-remove-relationships.md).

## Attachments

Use the **Attachments** section to keep supporting documents with the asset record, such as model cards, dataset cards, vendor contracts, and third-party documentation. Attached files open in the embedded document viewer, so reviewers can read them without downloading the file.

## Lifecycle tasks

Lifecycle tasks open on the AI asset task page. The page loads for the onboarding and offboarding flows.

The page that opens depends on the lifecycle task:

-   An AI asset task of type Assessment in the Draft, Assigned, or Work in progress state opens the unified assessment home page.
-   A task linked to a risk assessment opens the risk assessment home page.
-   A task linked to a bulk risk assessment opens the risk assessment project page.
-   Any other task opens the AI asset task record.

The related lists on the AI asset record show these changes:

-   The risk assessment and regulatory risk assessment lists include the Number field.
-   The New button is available for AI assessment, risk assessment, and regulatory risk assessment records.
-   New related lists show indicators, AI cases, and related entities.

-   **[Update the use and purpose of an AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-asset-update-use-purpose.md)**  
Update the use and purpose values for an AI asset when its operating characteristics or business outcome change so that risk classifications and governance controls continue to reflect how the asset behaves.
-   **[Use and purpose fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-asset-use-purpose-fields.md)**  
Field and value reference for the **Use and purpose** section of an AI asset record. AI stewards and AI product owners reference these values during onboarding, reviews, and audits.
-   **[Associate a business application with an AI system](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-asset-associate-business-application.md)**  
Associate an existing business application with an AI system asset, independently of whether the Enterprise Architecture Workspace plugin is installed.

**Parent Topic:**[Working with AI asset records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-managing-ai-assets.md)

