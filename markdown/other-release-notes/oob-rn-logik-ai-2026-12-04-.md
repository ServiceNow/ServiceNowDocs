---
title: ServiceNow CPQ 2026/12/04 release notes
description: ServiceNow CPQ December 4, 2026 release notes include new enhancements and bug fixes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/other-release-notes/oob-rn-logik-ai-2026-12-04-.html
release: other
topic_type: reference
last_updated: "2026-12-04"
reading_time_minutes: 1
breadcrumb: [Logik.io available versions, OOB Other release notes]
---

# ServiceNow CPQ 2026/12/04 release notes

ServiceNow CPQ December 4, 2026 release notes include new enhancements and bug fixes.

## Schedule

This build upgrades ServiceNow CPQ environments according to the following schedule:

|Sector|Upgrade|
|------|-------|
|Demo|Thursday, Dec 03, 2026, 8 pm CT|
|Test|Thursday, Dec 03, 2026, 8 pm CT|
|Prod|Friday, Dec 11, 2026, 8 pm CT|

Example: an environment with URL, https://\[YourLogikURL\].prod.logik.io, receives this build Dec 11, 2026.

## Release notes

This release version includes the following new enhancements and fixes.

## Bound transaction line fetching

Transactions with many lines now load faster. The transaction GET API no longer returns an unlimited set of lines, which reduces payload size and response time on large transactions.

## Bug fixes

|Fix|Short description|
|---|-----------------|
|PRB2138332|Fixed issue where Shopify draft order line items were missing the \_build\_id attribute.|

## Additional resources

-   Request new features or enhancements through the [Idea portal](https://support.servicenow.com/ideas) on [Now Support](https://support.servicenow.com/now).
-   Connect with other ServiceNow CPQ users at [Now Community](https://www.servicenow.com/community/)

**Parent Topic:**[Logik.io available versions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/other/markdown/other-release-notes/oob-rn-logik-io.md)

