---
title: Customize ServiceNow Otto for Supplier Lifecycle Operations \(SLO\) to use the Virtual Agent chat
description: If you have the admin role, you can configure the ServiceNow Otto for Supplier Lifecycle Operations \(SLO\) application so that suppliers can use the generative AI skills in Source-to-Pay Workspace and in Core UI.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/supplier-lifecycle-operations/cust-now-assist-slo-va.html
release: brazil
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [generative AI, gen AI, genai, artificial intelligence]
breadcrumb: [Configure, ServiceNow Otto for SLO, Supplier Lifecycle Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Customize ServiceNow Otto for Supplier Lifecycle Operations \(SLO\) to use the Virtual Agent chat

If you have the admin role, you can configure the ServiceNow Otto for Supplier Lifecycle Operations \(SLO\) application so that suppliers can use the generative AI skills in Source-to-Pay Workspace and in Core UI.

## Before you begin

Role required: admin

## About this task

Use the AI Admin Hub to configure ServiceNow Otto for SLO. This console contains everything that you need to install the plugins and configure the generative AI skills. For additional information, see [Overview tab in AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configuring-now-assist.md).

## Procedure

1.  Install the ServiceNow Otto for Supplier Lifecycle Operations \(SLO\) plugin \(com.snc.sn\_supplier\_gen\_ai\).

    -   For information about the plugin dependencies and plugin activation order, see [Supporting information for ServiceNow Otto for Supplier Lifecycle Operations \(SLO\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/now-assist-slo-supporting-info.md).
    -   For information about the installation process, see [Install AI plugins in AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/install-now-assist-feature-plugins.md).
2.  Navigate to **All** &gt; **Conversational Interfaces** &gt; **Assistants**.

3.  From the list of existing LLM Virtual Agents, select **Now Assist in Virtual Agent - Supplier**.

4.  Review the details about Virtual Agent by selecting **Overview** and then selecting **Save and continue** to go to the next step in Guided Setup.

5.  Review the selected conversational skills by selecting **Now Assist skills** and then selecting **Save and continue** to go to the next step in Guided Setup.

6.  Review the selected portal by selecting **Display experience** and then selecting **Save and continue** to go to the next step in Guided Setup.

7.  Review the search sources by selecting **Information Sources** and then selecting **Save and continue** to go to the next step in Guided Setup.

8.  Review the branding information by selecting **Branding** and then selecting **Save and continue** to go to the next step in Guided Setup.

9.  Review the structure of the chat experience by selecting **Chat experience** and then selecting **Save and continue** to go to the next step in Guided Setup.

10. Review all the details by selecting **Review** and then selecting **Turn on**.


**Related topics**  


[Customize a ServiceNow Otto for Supplier Lifecycle Operations \(SLO\) skill for Case summarization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/now-assist-slo-cust-skill.md)

[Configure skill input for ServiceNow Otto for Supplier Lifecycle Operations \(SLO\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/now-assist-slo-skill-input-triggers.md)

