---
title: Configure Eligibility Rules Engine in Social Benefits Playbook
description: The eligibility criteria in Social Benefits Playbook allows an agent to confirm whether an applicant is eligible for the benefit program being requested.​
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-configure-eligibility-sbp.html
release: brazil
topic_type: concept
last_updated: "2025-07-31"
reading_time_minutes: 1
breadcrumb: [Social Benefits Playbook, Playbooks and Solutions, Configure agent workspaces, Configure, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure Eligibility Rules Engine in Social Benefits Playbook

The eligibility criteria in Social Benefits Playbook allows an agent to confirm whether an applicant is eligible for the benefit program being requested.​

This section provides information for setting up PaCE \(Policy as Code Engine\) and using it within the Social Benefits Playbook. Eligibility policies are defined, tested, and published in the Policy Management home, mapped to one or more benefit types, and updated as laws and regulations change.

The playbook uses eligibility criteria, a series of questions posed to the applicant, to enable the agent to confirm eligibility for the requested benefit program. Applying criteria up front may aid in deflecting applications from ineligible applicants.

Eligibility criteria is established by performing the following:

-   Create a checklist template for the benefit program class.
-   Add the eligibility checklist to the benefit program record producer.
-   Map the checklist to the corresponding benefit program class.

If the applicant satisfies all eligibility criteria, the agent can proceed with case creation. If the applicant does not fulfill at least one of the eligibility criteria, case creation is blocked.

