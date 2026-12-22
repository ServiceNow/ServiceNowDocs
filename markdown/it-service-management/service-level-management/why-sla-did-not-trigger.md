---
title: Understand why an SLA did not trigger as expected
description: Describes the conditions when an SLA might not trigger as expected.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/service-level-management/why-sla-did-not-trigger.html
release: brazil
product: Service Level Management
classification: service-level-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [SLA timeline, Service Level Management reference, Service Level Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Understand why an SLA did not trigger as expected

Describes the conditions when an SLA might not trigger as expected.

Using Task SLA -1 \(highlighted in the screenshot\) as an example, an SLA Manager may have expected this SLA to trigger earlier.

\[Omitted image "why-sla-did-not-trigger-1.png"\] Alt text: SLA Timeline

To troubleshoot this inconsistency, the SLA Manager can enable **Show all task updates** from the settings menu in the upper right of the SLA timeline. The SLA timeline displays task updates that do not cause an SLA stage change as a white triangle.

\[Omitted image "why-sla-did-not-trigger-2.png"\] Alt text: Show all task updates toggle button

If you select the first or second task updates that did not cause a stage change, the details section displays the SLA start conditions and the task values that are key to trigger the start condition. In this case, the Configuration Item field is not populated and the SLA Definition conditions are defined to trigger when the Configuration Item is defined as the CI SAN 001.

\[Omitted image "why-sla-did-not-trigger-3.png"\] Alt text: SLA Definition Conditions

On inspecting the details for the task update that triggered the SLA start condition, you can find that the configuration item is set to Storage Area Network 001 and this matches the SLA definition start condition.

**Show all task updates** helps SLA Managers understand why an SLA may not have behaved as expected.

\[Omitted image "why-sla-did-not-trigger-4.png"\] Alt text: SLA conditions that caused stage change

**Parent Topic:**[SLA timeline](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/service-level-management/c_SLATimeline.md)

