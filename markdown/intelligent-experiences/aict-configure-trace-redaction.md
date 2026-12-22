---
title: Configure trace redaction
description: Choose which kinds of sensitive values are replaced in traces from external AI systems before Super Intelligence Control Tower stores them.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-configure-trace-redaction.html
release: brazil
topic_type: task
last_updated: "2026-11-17"
reading_time_minutes: 1
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, trace redaction, data privacy, data patterns]
breadcrumb: [Data privacy, Configure, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Configure trace redaction

Choose which kinds of sensitive values are replaced in traces from external AI systems before Super Intelligence Control Tower stores them.

## Before you begin

Your instance must have a Data Privacy entitlement, which includes the com.glide.data\_privacy and com.snc.data\_discovery plugins, or an active Data Privacy trial.

A user who can open Control Tower and also has the data\_privacy\_admin role can change these settings after elevating to the data\_privacy\_admin role. Users with the admin role can view these settings but can't change them.

Role required: sn\_ai\_governance.ai\_steward and sn\_ai\_observe.ai\_observability\_admin

## About this task

Each change is saved and sent to the trace pipeline as soon as you make it. Changes apply to traces collected after the change. Traces already stored keep their original content. For how trace redaction works, see [Configuring data privacy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-data-privacy.md).

## Procedure

1.  Navigate to **All** &gt; **Super Intelligence Control Tower** &gt; **Home** &gt; **Settings** &gt; **Data privacy**.

2.  Select the **External AI systems** tab.

3.  To turn trace redaction on or off for the instance, select the toggle next to **Sensitive data anonymization from external traces &amp; spans**.

    A message confirms the change, and the badge next to **Sensitive data detection and anonymization** shows **Discovery on** or **Discovery off**. While trace redaction is off, the data pattern rows are dimmed and keep their settings.

4.  To include or exclude a data pattern, select the toggle in the **Enabled** column of its row.

    While a change is saving, the other toggles are unavailable. If a change can't be saved, the toggle returns to its previous setting and an error message explains why.

    A message names the data pattern and confirms the change.


## Result

In traces collected from now on, values that match an enabled data pattern are replaced with synthetic values before the traces are stored.

## What to do next

To redact kinds of values that the installed data patterns don't cover, add data patterns to the trace redaction policy in Data Privacy. For details, see [Create anonymization techniques](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/dps-create-anonymization-techniques.md).

**Parent Topic:**[Configuring data privacy](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-data-privacy.md)

