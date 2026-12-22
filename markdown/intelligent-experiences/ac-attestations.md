---
title: Attestations
description: Respond to a request in Super Intelligence Control Tower to acknowledge a compliance policy that applies to a managed AI asset you own or steward.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/ac-attestations.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [attestation, policy acknowledgement, compliance]
breadcrumb: [Managing tasks and approvals, Address action items, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# Attestations

Respond to a request in Super Intelligence Control Tower to acknowledge a compliance policy that applies to a managed AI asset you own or steward.

Unlike a case, an issue, or a policy exception, you don't create an attestation. Control Tower generates an attestation when a compliance policy that applies to a managed AI asset requires acknowledgment from the asset's steward or owner. Activity Center surfaces the attestation, but selecting it takes you to the **AI Risk and Compliance Workspace**, where you review the policy and record your response.

## Attestation lifecycle

An attestation starts with no response. You review the policy and choose how to respond: accept it to confirm the asset complies, or decline it if the asset doesn't. If the asset can't currently meet the policy, you can request an exception instead of attesting directly; see [Policy exceptions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ac-policy-exceptions.md) for more information. Control Tower can also exempt an attestation if the policy no longer applies to the asset, or cancel it if it's no longer needed.

## Where attestations appear

Attestations appear on the **Attestations** sub-tab of the **Team** and **Assigned to you** tabs in Activity Center, depending on assignment.

