---
title: AI Passport properties
description: System properties control the AI Passport APIs and automatic passport reissue.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-passport-properties.html
release: brazil
topic_type: reference
last_updated: "2026-12-14"
reading_time_minutes: 1
keywords: [AI Passport, sn\_ai\_passport properties]
breadcrumb: [AI Passport, Working with AI asset records, Discover and manage AI assets, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# AI Passport properties

System properties control the AI Passport APIs and automatic passport reissue.

## AI Passport properties

These system properties control automatic reissue and the AI Passport APIs.

|Property|Description|
|--------|-----------|
|`sn_ai_passport.enabled`|Turns the AI Passport APIs on or off. Default: true.|
|`sn_ai_passport.scheduled.reissuance.enabled`|Turns automatic reissue on or off. Default: true.|
|`sn_ai_passport.scheduled.reissuance.expiry_window_days`|Number of days before `valid_to` that the job treats a passport as nearing expiry. Allowed values are 1 to 15. A value outside this range is set to the nearest limit. Default: 5.|
|`sn_ai_passport.scheduled.reissuance.batch_size`|Maximum number of passports the job reissues in one run. Default: 500.|

**Parent Topic:**[AI Passport](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-agent-passport.md)

**Related topics**  


[Automatic passport reissue](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-passport-auto-renewal.md)

[AI Passport APIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-passport-apis.md)

