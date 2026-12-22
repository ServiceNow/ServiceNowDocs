---
title: Policy status aggregation in a multi-product release
description: In a multi-product release, the policy run statuses of releases for all primary and included products are rolled up to the policy status of the main release.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/digital-product-release/dpr-policy-status-aggregation.html
release: brazil
product: Digital Product Release
classification: digital-product-release
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Reference, Digital Product Release, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Policy status aggregation in a multi-product release

In a multi-product release, the policy run statuses of releases for all primary and included products are rolled up to the policy status of the main release.

## Example of a policy status aggregation

Consider a release with a primary product or service and three related products. Each phase has policies mapped to it. You can run policies on the current phase from the main release or from an included product release.

**Note:** Removing a policy from an in-progress phase triggers automatic re-evaluation of the remaining policies. The aggregated policy status for the phase is recalculated based on the remaining policies.

When a product is added to a multi-product release after the release starts, its phase policy status is included in the aggregated status using the same precedence order. The release advances to the next phase after all products, including newly added ones, are compliant.

The following table shows how the aggregated status is calculated from the status of each release.

|Status for primary product or service|Status for included product 1|Status for included product 2|Status for included product 3|Aggregated status on the main release|
|-------------------------------------|-----------------------------|-----------------------------|-----------------------------|-------------------------------------|
|In progress|Compliant|Compliant|Compliant|**In progress**|
|Not run|Not run|Not run|Not run|**Not run**|
|Not run|Non-compliant|Non-compliant|Non-compliant|**Not run**|
|Not run|Compliant|Compliant|Compliant|**Not run**|
|Non-compliant|Compliant|Compliant|Compliant|**Non-compliant**|
|Compliant|Compliant|Compliant|Compliant|**Compliant**|
|Compliant|Compliant|Compliant|Compliant with exception|**Compliant with exception**|

**Parent Topic:**[Digital Product Release reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/digital-product-release/dpr-reference.md)

