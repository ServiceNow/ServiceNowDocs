---
title: Configuring data privacy
description: Keep personal information out of the AI interaction data that Super Intelligence Control Tower stores, using data patterns from Data Privacy.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-configuring-data-privacy.html
release: brazil
topic_type: concept
last_updated: "2026-11-17"
reading_time_minutes: 3
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, data privacy, trace redaction, anonymization, PII]
breadcrumb: [Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Configuring data privacy

Keep personal information out of the AI interaction data that Super Intelligence Control Tower stores, using data patterns from Data Privacy.

The prompts and responses that pass through your AI systems often carry personal information, such as a customer email address or a card number pasted into a chat. When Control Tower collects traces to evaluate those systems, it stores that content along with the scores. Personal information in stored trace data is visible to anyone with access to trace details, and it adds to what your privacy, retention, and audit policies must cover.

The data privacy settings control how Control Tower handles sensitive data for two kinds of AI systems. For external AI systems, trace redaction replaces sensitive values in trace content before the trace is stored. For ServiceNow AI systems, you can review which data patterns mask sensitive data during AI processing. Both rely on data patterns from Data Privacy. Trace redaction also requires a Data Privacy entitlement or an active trial.

## How trace redaction works

Trace redaction applies to traces from external AI systems. As each trace arrives, the trace pipeline checks the inputs and outputs of the trace and its spans against the enabled data patterns. Each matching value is replaced with a synthetic value before the trace is stored on your instance. The original value never reaches the instance, and the replacement can't be reversed.

Each data pattern describes the format of one kind of sensitive value, such as an email address, a phone number, or a payment card number. Because detection is based on format, trace redaction finds values that follow a known structure. Personal information without a fixed format, such as a person's name or a street address, falls outside the default patterns. For the patterns that are installed, see [Default data patterns for trace redaction](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-trace-redaction-patterns.md).

Trace redaction has an instance-wide switch and a switch for each data pattern. Turning redaction off for the instance pauses all replacement and keeps your pattern choices for when you turn it back on.

Changes apply to traces collected after you make them. Traces already stored keep their original content until your trace retention period removes them. For retention options, see [Configure trace data retention and access](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-configure-trace-retention.md).

The default data patterns come from Data Privacy. To redact other kinds of values, add data patterns to the trace redaction policy in Data Privacy. For details, see [Create anonymization techniques](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/dps-create-anonymization-techniques.md).

## Data masking for ServiceNow AI systems

For ServiceNow AI systems, Data Privacy masks sensitive data while ServiceNow Otto processes a request. The data privacy settings list which data patterns are active for that masking. You change those patterns in Data Privacy, which requires the data\_privacy\_admin role. This feature also requires the PII Sanitization Policy skill to be activated, which is part of Data Privacy

## Effects on monitoring and security

When trace redaction is on, trace details in monitoring show synthetic values in place of the original values, in the inputs and outputs of both traces and spans. For how trace data is structured, see [Sessions, traces, and spans](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/mon-ai-sessions-traces-spans.md).

Trace redaction covers trace data only. Conversations that Shadow AI captures from employee devices keep their original content. For details, see .

-   **[Configure trace redaction](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configure-trace-redaction.md)**  
Choose which kinds of sensitive values are replaced in traces from external AI systems before Super Intelligence Control Tower stores them.
-   **[Default data patterns for trace redaction](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-trace-redaction-patterns.md)**  
Check which kinds of sensitive values trace redaction in Super Intelligence Control Tower replaces by default in traces from external AI systems.

**Parent Topic:**[Configuring Super Intelligence Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring.md)

