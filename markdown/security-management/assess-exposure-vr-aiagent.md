---
title: Assess your vulnerability exposure with generative AI
description: Chat with an AI agent to help you assess the potential exposure of your configuration items and your business services to vulnerabilities.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/security-management/assess-exposure-vr-aiagent.html
release: australia
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Use, Unified Security Exposure Management, Security Operations]
---

# Assess your vulnerability exposure with generative AI

Chat with an AI agent to help you assess the potential exposure of your configuration items and your business services to vulnerabilities.

## Before you begin

**Note:** Depending on your license, you will have access to certain application features, generative AI skills, agentic workflows, and AI agents. For more information, see [ServiceNow product tiers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/ai-native-sku-overview.md).

**Important:** Beginning with the December 2026 release, this agentic workflow is turned OFF by default.

Roles required: sn\_vul.vulnerability\_admin or sn\_vul.vulnerability\_analyst

## Procedure

1.  Select the ServiceNow Otto® icon \(\[Omitted image "bus-ai-otto.svg"\] Alt text:\) on the header page from anywhere in your instance.

    The ServiceNow Otto® panel is displayed. If you don't see the ServiceNow Otto® icon in the header on the page, you must activate the ServiceNow Otto® panel. For more information, see [Activate the ServiceNow Otto panel standard chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/activate-now-assist-panel.md).

    The following steps show you how to request current vulnerability data and create a watch topic based on the returned results. You can also determine the overall impact a vulnerability might have on your environment.

2.  Select the **Assess vulnerability exposure** option and enter a request in natural language to see if you’re exposed to any recent vulnerabilities, for example, **What are the recent CISA vulnerabilities?**

    The Assess vulnerability exposure agentic workflow is on-demand. You can enter any query in natural language, but consider using the prompts described in the following table and steps to start. These prompts might help you get familiar with the vulnerability data that is available and what you can do with it.

    Your conversation is saved until you start a new chat. If the conversation ends unexpectedly, start a new chat. To start a new chat, select the New chat icon \(\[Omitted image "icon-zoom-in.png"\] Alt text: New chat icon.\).

    |Your request or response|Description|
    |------------------------|-----------|
    |**What are the recent CISA vulnerabilities?**|"**Recent**" in this question refers to new vulnerabilities that have surfaced during the last seven days. Seven days \(one week\) is the default time period for the agentic workflow. If you want to search for new vulnerabilities for a specific time period other than seven days, type in a value that occurs in the past. An example might be, **What are the recent vulnerabilities for the past 30 days?**|
    |**Yes, create a watch topic for the vulnerability CVE-2018-9065.**|When asked if you want to create a watch topic, you might prefer to be specific in your response. For example,confirm the request and type in a specific vulnerability in the format: **CVE-2018-9065**.|
    |**Can you give me a detailed impact analysis for the CVE-2018-9065 vulnerability?**|Potential impact analysis of vulnerabilities is supported only for affected business services and configuration item classes.|
    |**Show output for the previous question.**|Request the agent to review your previous question if it doesn't give you an answer.|
    |**End the session**, or **Stop**.|End the conversation.|

    **Note:**

    Your entry doesn’t specify a range. As a result, the agent gathers Cybersecurity and Infrastructure Security Agency \(CISA\) exploitable vulnerability data about your assets and returns information from the last seven days.

    The Common Vulnerabilities and Exposures \(CVE\) vulnerabilities that impact your assets and have vulnerable items associated with them in your environment are listed.

    You might see that the agent also returns aliases that match CVEs. Aliases are reported if you’re using third-party scanners to import your vulnerability data. For example, `CVE-2018-8627 (alias: TEN-119686, TEN-119596) with severity Medium has 4 vulnerable items (VITs).` This response indicates that the vulnerability was discovered and imported by the Tenable \(TEN\) scanner product.

3.  Select the CISA Known Exploitable Vulnerabilities link for information about all the CVEs that were returned.

    The list opens in a new tab in UI16.

4.  Return to the chat and enter a request for the agent to create a watch topic for a CVE at the prompt, for example, **Yes, create a watch topic for the vulnerability CVE-2018-9065.**

    The agent proposes a name for your watch topic and asks for confirmation. You can change the name.

5.  Enter **OK**.

6.  Select the link to view the watch topic in the Vulnerability Manager workspace and view more details and the vulnerable items that are associated with the CVE.

    The list opens in a new tab in UI16. After reviewing the data, you might decide you want more information about the impact the CVE has on your other assets.

7.  Return to the Now Assist panel and enter and request the agent for a detailed impact analysis, for example, **Can you give me a detailed impact analysis for the CVE-2018-9065 vulnerability?**

    This request returns information about your configuration items and business services that are affected by this CVE. It provides a criticality breakdown, a list of business services that are impacted, and a list of the classes of affected configuration items. There is also a link for more detailed information.

8.  Request an overall vulnerability exposure assessment for a specific business service.

    Information about the business service includes associated vulnerable items, criticality \(risk\) and the configuration items by class are listed.


**Parent Topic:**[Using Unified Security Exposure Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/using-unified-security-exposure-management.md)

