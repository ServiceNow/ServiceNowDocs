---
title: Automatic passport reissue
description: A scheduled job reissues AI Passports that are nearing the end of their validity period.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/aict-passport-auto-renewal.html
release: australia
topic_type: concept
last_updated: "2026-12-14"
reading_time_minutes: 1
keywords: [AI Passport, passport auto renewal, passport reissuance, sn\_ai\_passport properties]
breadcrumb: [AI Passport, Working with AI asset records, Discover and manage AI assets, Super Intelligence Control Tower, Enable AI experiences]
solution_area: Platform
---

# Automatic passport reissue

A scheduled job reissues AI Passports that are nearing the end of their validity period.

\[Omitted image "aict-passport-reissuance-property.png"\] Alt text: System Property form for sn\_ai\_passport.scheduled.reissuance.enabled, showing the description, the true or false type, and the value true

Property name: `sn_ai_passport.scheduled.reissuance.enabled`

This property turns automatic reissue on or off. It's on by default, so a scheduled job reissues passports five days before their validity period ends. To turn it off, set the value to `false`. Passports then aren't reissued automatically and expire when their validity period ends.

**Parent Topic:**[AI Passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-agent-passport.md)

**Related topics**  


[AI Passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-agent-passport.md)

[How to issue a passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-issue-an-agent-passport.md)

[AI Passport properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/aict-passport-properties.md)

