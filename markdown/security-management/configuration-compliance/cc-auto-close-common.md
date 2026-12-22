---
title: Automatic closing of test results
description: You can automatically close test results \(TRs\) associated with retired configuration items \(CIs\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/configuration-compliance/cc-auto-close-common.html
release: brazil
product: Configuration Compliance
classification: configuration-compliance
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Use, Configuration Compliance, Unified Security Exposure Management, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Automatic closing of test results

You can automatically close test results \(TRs\) associated with retired configuration items \(CIs\).

To configure the auto-close option, navigate to the system property **sn\_vulc.auto\_close\_test\_results\_linked\_to\_retired\_CIs** and set it to true. To automatically close TRs related to retired CIs, see [Automatically close test results related to retired CIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/configuration-compliance/cc-auto-close-vis.md).

For information on working with retired configuration items, see [Working with retired configuration items in Configuration Compliance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/configuration-compliance/cc-working-with-retired-CIs.md).

**Note:** Starting with v14.9 of Configuration Compliance, the following terms have been renamed:

|Terminology prior to v14.9|Terminology v14.9 onwards|
|--------------------------|-------------------------|
|Test Result Group|Remediation Task|
|Group Rules|Remediation Task Rules|
|Policy|Test group|

