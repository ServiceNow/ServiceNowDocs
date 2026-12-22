---
title: Configure prompt injection detection for HR Service Delivery
description: Configure prompt injection detection to protect the ServiceNow Otto for HR Service Delivery \(HRSD\) application from malicious inputs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/now-assist-for-hrsd/config-na-sd-prompt-injection.html
release: brazil
product: Now Assist for HRSD
classification: now-assist-for-hrsd
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure AI guardrails, Configure, ServiceNow Otto for HR Service Delivery \(HRSD\), HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Configure prompt injection detection for HR Service Delivery

Configure prompt injection detection to protect the ServiceNow Otto for HR Service Delivery \(HRSD\) application from malicious inputs.

## Before you begin

Role required:sn\_hr\_core.admin or sn\_hr\_gen\_ai.admin

## About this task

AI Guardian monitors AI inputs to detect attempts to override LLM instructions or expose restricted information. To learn more, see [AI Guardian](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-guardian.md).

## Procedure

1.  Navigate to **All** &gt; **AI Admin Hub** &gt; **Settings**.

2.  In the side panel, select **Prompt Injection**.

3.  Select the **Enable at instance level** toggle to activate prompt injection detection at the instance, if it is not already enabled.

    \[Omitted image "na-guardian-prompt-injection.png"\] Alt text: Prompt Injection guardrail settings at instance level with the "Log the output" action and "Medium" severity level selected.

4.  In the **Choose an action when prompt injection is detected** section, select one of the following options to handle the detected attacks:

    -   To log the request and conversation while keeping the model response visible to the user, select **Log the output**.
    -   To block the model response and log the request and conversation, select **Block the response and log the output**.
5.  In the **Select the attack severity level to check for prompt injection** section, select a severity level to check for prompt injection.

    -   To flag even the slightest hints of injection or manipulation attempts, select **Low**.
    -   To flag clear or moderate prompt injection attempts, select **Medium**.
    -   To flag only high certainty prompt injection attempts, select **High**.
6.  In the **Product-specific configuration for skills** section, activate the HRSD skill.

    The Prompt injection for the selected skill page opens.

    1.  In the **Choose an action when prompt injection is detected** section, select the detection mode for the skill:

        -   To log the request and conversation while keeping the model response visible to the user, select **Log the output**.
        -   To block the model response and log the request and conversation, select **Block the response and log the output**.
    2.  In the **Select the attack severity level to check for prompt injection** section, select a severity level, **Low**, **Medium**, or **High**.

    The skill uses the configured detection mode, or the global setting if it is stricter.

7.  Select **Save**.


