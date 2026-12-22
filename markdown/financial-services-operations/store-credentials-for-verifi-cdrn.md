---
title: Storing credentials for Verifi CDRN
description: Credential storage information for securely managing Issuer ID and Shared Secret values for Financial Services Operations Integration with Verifi.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/store-credentials-for-verifi-cdrn.html
release: brazil
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure the Authentication Profile, Configure Financial Services Operations Integration with Verifi, Pre-dispute resolution configuration, Dispute Management, Configure, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Storing credentials for Verifi CDRN

Credential storage information for securely managing Issuer ID and Shared Secret values for Financial Services Operations Integration with Verifi.

|Credential|Suggested Store Key|Notes|
|----------|-------------------|-----|
|UAT Issuer ID|verifi.cdrn.uat.issuer\_id|Numeric string, e.g. "11743".|
|UAT Shared Secret|verifi.cdrn.uat.secret|32-character string; keep separate from Production.|
|Production Issuer ID|verifi.cdrn.prod.issuer\_id|Different value from UAT.|
|Production Shared Secret|verifi.cdrn.prod.secret|Different value from UAT.|

