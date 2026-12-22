---
title: Explore flow execution analysis
description: Summarize flow execution details and get recommendations to resolve errors with generative AI.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/build-workflows/workflow-studio/explore-flow-execution-analysis.html
release: brazil
product: Workflow Studio
classification: workflow-studio
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Flow execution analysis, Build flows, Flows, subflows, and actions, Workflow Studio, Build workflows]
solution_area: Platform
solution_area_id: SOLU014
---

# Explore flow execution analysis

Summarize flow execution details and get recommendations to resolve errors with generative AI.

## Activation

The flow summarization skill is installed with the ServiceNow Otto for Creator \(sn\_now\_creator\) application. You can install this application from the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Benefits

Enable flow execution analysis to gain these benefits.

-   Summarize flow execution details when flow reporting is off.
-   Identify potential causes of flow errors.
-   Resolve flow errors with suggested fixes.

## Supported LLMs

You can use Now LLM Service, Azure OpenAI, Google Gemini or Anthropic Claude as the AI model provider for all generative AI skills and AI agents. Use the Configuration Controls in [Super Intelligence Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-landing.md) to define which options are available, then set the skill-level preferences in the [AI Admin Hub console](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/manage-large-language-models.md). For more information, see [Large language models on the ServiceNow AI Platform](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/exploring-large-language-models.md).

## Flow analysis

\[Omitted image "flow-execution-analysis-animated.gif"\] Alt text: Flow execution analysis sidebar option.

You can generate and view a flow execution analysis from the Workflow Studio sidebar.

\[Omitted image "flow-execution-analysis-01.png"\] Alt text: Flow execution analysis sidebar option.

From the Analysis sidebar, you can generate an analysis of the flow execution details. A flow that has never been analyzed displays a **Analyze flow** button.

\[Omitted image "example-flow-execution-analysis-01.png"\] Alt text: Flow execution analysis sidebar option

An existing flow analysis lists its creation date.

\[Omitted image "example-flow-execution-analysis-02.png"\] Alt text: Flow analysis containing Root Cause Analysis and Potential Fixes sections

The **Root Cause Analysis** and **Potential Fixes** sections contain information and suggestions to potentially improve your flow.

## Flow reporting requirements

Flow execution analysis requires flow execution details to analyze. When flow reporting is on, you can analyze any flow using information from its flow execution details. When flow reporting is off, you can only analyze flows that are in an error state using information from the flow context record. For more information about setting flow reporting, see [Activate flow reporting](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/workflow-studio/enable-flow-reporting.md).

## AI limitations

This application uses artificial intelligence \(AI\) and machine learning, which are rapidly evolving fields of study that generate predictions based on patterns in data. As a result, this application may not always produce accurate, complete, or appropriate information. Furthermore, there is no guarantee that this application has been fully trained or tested for your use case. To mitigate these issues, it is your responsibility to test and evaluate your use of this application for accuracy, harm, and appropriateness for your use case, employ human oversight of output, and refrain from relying solely on AI-generated outputs for decision-making purposes. This is especially important if you choose to deploy this application in areas with consequential impacts such as healthcare, finance, legal, employment, security, or infrastructure. You agree to abide by [ServiceNow’s AI Acceptable Use Policy](https://www.servicenow.com/ai-acceptable-use-policy.html), which may be updated by ServiceNow.

**Parent Topic:**[Flow execution analysis](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/workflow-studio/flow-execution-analysis-landing.md)

