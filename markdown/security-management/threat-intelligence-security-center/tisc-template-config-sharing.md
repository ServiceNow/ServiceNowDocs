---
title: Template Configuration for Intelligence Sharing
description: Create and publish an outbound intelligence sharing template to define how threat intelligence is shared from the source TISC instance to the target instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/threat-intelligence-security-center/tisc-template-config-sharing.html
release: brazil
product: Threat Intelligence Security Center
classification: threat-intelligence-security-center
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [outbound intelligence sharing template, sharing profile, global sharing rules, template configuration]
breadcrumb: [Manual and Automated Sharing using flows, Share Threat Intelligence data between TISC instances, Administer, Threat Intelligence Security Center, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Template Configuration for Intelligence Sharing

Create and publish an outbound intelligence sharing template to define how threat intelligence is shared from the source TISC instance to the target instance.

The template determines which profiles are included, which sharing settings are applied, and which record fields are shared to the target instance. Configure and publish the global sharing rules to control what intelligence data the source instance shares outbound:

Role required: sn\_sec\_tisc.admin

1.  Create and publish an outbound intelligence sharing template with the required configuration. For more information, see [Configuring Outbound Intel Sharing Templates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/threat-intelligence-security-center/tisc-intel-sharing-templates.md).
2.  Associate the published template with the outbound intelligence profile configured for the target TISC instance to begin sharing intelligence data.

