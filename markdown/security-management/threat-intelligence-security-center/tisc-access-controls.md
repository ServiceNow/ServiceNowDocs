---
title: Access controls for a case
description: Allow access controls specific to a case.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/threat-intelligence-security-center/tisc-access-controls.html
release: brazil
product: Threat Intelligence Security Center
classification: threat-intelligence-security-center
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [access controls, case access controls, restrict case access]
breadcrumb: [Enforced Restrictions for case\(s\), Creating cases using Threat Analyst Workbench, Threat Analyst Workbench, Use, Threat Intelligence Security Center, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Access controls for a case

Allow access controls specific to a case.

|Role|Access|Description|
|----|------|-----------|
|sn\_sec\_tisc.restriction\_access\_manager|Read access|External Users added here will get access to view the case form but will not be able to edit any field in the case or perform any action.|
|Privileged access|External Users added here will get access to edit any field in the case form but will not be allowed to run orchestrations.|
|sn\_sec\_tisc.special\_access\_read\_manager|Read access|External Users added here will get access to view the case form but will not be able to edit any field in the case or perform any action.|
|sn\_sec\_tisc.special\_access\_write\_manager|Privileged access|External Users added here will get access to edit any field in the case form but will not be allowed to run orchestrations.|

**Parent Topic:**[Enforced Restrictions for case\(s\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/threat-intelligence-security-center/tisc-enforced-restrictions.md)

