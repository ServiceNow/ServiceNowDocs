---
title: Mastercard compliance updates
description: Mastercard compliance changes in each store release include the reference documents, affected applications and versions, and what was added, changed, or retired.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/dispute-management-compliance-updates-mastercard.html
release: brazil
topic_type: concept
last_updated: "2026-10-23"
reading_time_minutes: 7
keywords: [compliance updates, Mastercard, chargeback rules, dispute intake questionnaire, card network, dispute management]
breadcrumb: [Mastercard disputes reference, Dispute Management, Reference, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Mastercard compliance updates

Mastercard compliance changes in each store release include the reference documents, affected applications and versions, and what was added, changed, or retired.

Mastercard updates its dispute and chargeback rules regularly. For each store release, the following sections summarize the Mastercard changes delivered, the reference documents they're based on, and the applications they affect. Select a release notes link for the full details of these changes.

The newest store release appears first. Each release has these parts:

-   Release summary: impacted applications with versions, and reference documents.
-   Mastercard changes: the impacted feature, including any dispute intake questionnaire changes, and whether elements were added, changed, or retired.

## October 2026 store release: release summary

<table id="dispute-management-compliance-updates-mastercard-store-2026-10-summary-table"><tbody><tr><td>

Impacted applications

</td><td>

-   Dispute Rules Content Pack for Mastercard, version 5.2.2
-   Financial Services Card Operations, version 15.3.3

</td></tr><tr><td>

Mastercard reference documents

</td><td>

Mastercard announcements dated July and August 2026, and the Mastercard Chargeback Guide. For details, see the [Dispute Rules Content Pack for Mastercard release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/dispute-rules-content-pack-for-mastercard-rn.md) and the [https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/financial-services-card-operations-rn.md](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/financial-services-card-operations-rn.md).

</td></tr></tbody>
</table>## October 2026 store release: Mastercard changes

<table id="dispute-management-compliance-updates-mastercard-store-2026-10-changes-table"><thead><tr><th>

Application

</th><th>

Impacted feature

</th><th>

What has changed

</th><th>

Mastercard reference doc

</th></tr></thead><tbody><tr><td>

[Dispute Rules Content Pack for Mastercard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-the-dispute-rules-content-pack-for-mastercard.md) 5.2.2

</td><td>

Transaction data: processing code and merchant advice code fields

</td><td>

Added: New choice values on the Financial Transaction Authorization table, to align with current Mastercard authorization data requirements. For details, see [FSO Core Banking tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/fso-core-banking-tables.md) and the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/dispute-rules-content-pack-for-mastercard-rn.md).

</td><td>

Mastercard Network Processing Dual Message Authorization System Guide, and Mastercard Chargeback Guide dated 05-May-2026

</td></tr><tr><td>

[Dispute Rules Content Pack for Mastercard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-the-dispute-rules-content-pack-for-mastercard.md) 5.2.2

</td><td>

Chargeback rules: RC 4871 \(Chip Liability Shift, Lost, Stolen, or Non-Reloadable Instrument \(NRI\) Fraud\)

</td><td>

Changed: A dispute is ineligible when it's raised more than three days after the fraud report. Before this release, it was ineligible when raised fewer than three days after the report. The fraud report ID requirement is unchanged. The decline reason text matches the current Chargeback Guide. For details, see [Mastercard disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/mastercard-disputes.md) and the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/dispute-rules-content-pack-for-mastercard-rn.md).

</td><td>

Mastercard Chargeback Guide dated 05-May-2026

</td></tr><tr><td>

[Dispute Rules Content Pack for Mastercard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-the-dispute-rules-content-pack-for-mastercard.md) 5.2.2

</td><td>

Chargeback rules: RC 4870 and RC 4871

</td><td>

Changed: -   A dispute is ineligible when the same card account has two or more prior fraud chargebacks raised before the disputed transaction's authorization date.
-   In the dispute intake questionnaire, new fraud type values are available for the Mastercard fraud type question. See [Dispute intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-intake-overview.md).

For details, see the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/dispute-rules-content-pack-for-mastercard-rn.md).

</td><td>

Mastercard Chargeback Guide dated 05-May-2026

</td></tr><tr><td>

[Dispute Rules Content Pack for Mastercard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-the-dispute-rules-content-pack-for-mastercard.md) 5.2.2

</td><td>

Chargeback rules: RC 4853 \(Refund Not Processed\)

</td><td>

Changed: For disputes with MCC 3000–3999, 4411, 4511, 4722, 6513, 7011, 7512, 7519, or 7922, a dispute is ineligible only when the merchant provided a voucher for future use. The merchant must also have disclosed the voucher in its terms and conditions. Before this release, the MCC alone made the dispute ineligible. For details, see [Mastercard disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/mastercard-disputes.md) and the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/dispute-rules-content-pack-for-mastercard-rn.md).

</td><td>

Mastercard Chargeback Guide dated 05-May-2026

</td></tr><tr><td>

[Financial Services Card Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/fso-card-operations.md) 15.3.3

</td><td>

Dispute intake questionnaire: Voucher for future use question

</td><td>

Changed: The question now also displays for Refund Not Processed disputes when the transaction has MCC 3000 through 3999, 4411, 4511, 4722, 6513, 7011, 7512, 7519, or 7922. For details, see [Dispute intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-intake-overview.md) and the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/financial-services-card-operations-rn.md).

</td><td>

Mastercard Chargeback Guide dated 05-May-2026

</td></tr></tbody>
</table>## September 2026 store release: release summary

<table id="dispute-management-compliance-updates-mastercard-store-2026-09-summary-table"><tbody><tr><td>

Impacted applications

</td><td>

Dispute Rules Content Pack for Mastercard, version 5.1.0

</td></tr><tr><td>

Mastercard reference documents

</td><td>

Mastercard Chargeback Guide, October 2026 rule changes. For details, see the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/dispute-rules-content-pack-for-mastercard-rn.md).

</td></tr></tbody>
</table>## September 2026 store release: Mastercard changes

|Application|Impacted feature|What has changed|Mastercard reference doc|
|-----------|----------------|----------------|------------------------|
|[Dispute Rules Content Pack for Mastercard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-the-dispute-rules-content-pack-for-mastercard.md) 5.1.0|Transaction data: transit transaction type indicator|Added: A new field on the Financial Transaction table, sourced from the Mastercard clearing API, supports transit chargeback eligibility rules. For details, see [FSO Core Banking tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/fso-core-banking-tables.md) and the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/dispute-rules-content-pack-for-mastercard-rn.md).|Mastercard announcement: GLB 13373.2 Introducing Transit Transaction Type Indicators|
|[Dispute Rules Content Pack for Mastercard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-the-dispute-rules-content-pack-for-mastercard.md) 5.1.0|Decision tables: rule effective date input|Added: A new input calculates the days until a Mastercard rule takes effect, so conditions switch on the effective date without editing decision tables. The input is used in the RC 4808, 4837, 4849, 4870, and 4871 decision tables. For details, see [Mastercard disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/mastercard-disputes.md) and the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/dispute-rules-content-pack-for-mastercard-rn.md).|Mastercard announcement: GLB 13977.1 Revised Standards for Authorization-related Chargebacks|
|[Dispute Rules Content Pack for Mastercard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-the-dispute-rules-content-pack-for-mastercard.md) 5.1.0|Chargeback rules: RC 4837, 4849, 4870, and 4871 \(fraud\)|Changed: The Mastercard Commercial Payments Account ineligibility condition applies only until October 23, 2026. The RC 4849 reason text matches the Chargeback Guide. For details, see [Mastercard disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/mastercard-disputes.md) and the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/dispute-rules-content-pack-for-mastercard-rn.md).|Mastercard announcement: GLB 13977.1 Revised Standards for Authorization-related Chargebacks|
|[Dispute Rules Content Pack for Mastercard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-the-dispute-rules-content-pack-for-mastercard.md) 5.1.0|Chargeback rules: RC 4808 \(Authorization\)|Added: A new Required Authorization Not Obtained \(RANO\) condition covers automated fuel dispenser transactions \(MCC 5542\) in Japan up to JPY 15,000. The condition applies at Contactless Chip \(CAT\) 1, CAT 2, and CAT 6 terminals, effective after October 23, 2026. For details, see [Mastercard disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/mastercard-disputes.md) and the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/dispute-rules-content-pack-for-mastercard-rn.md).|Mastercard announcement: GLB 13977.1 Revised Standards for Authorization-related Chargebacks|
|[Dispute Rules Content Pack for Mastercard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-the-dispute-rules-content-pack-for-mastercard.md) 5.1.0|Chargeback rules: RC 4808 transit claims|Changed: Transit First Ride Risk Framework \(TFRR\) and Transit First Ride Issuer Liability Framework \(FRIL\) claim conditions now read the transit transaction type indicator from the Financial Transaction table. Previously, conditions read from the Financial Transaction Authorization table. For details, see [Mastercard disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/mastercard-disputes.md) and the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/dispute-rules-content-pack-for-mastercard-rn.md).|Mastercard announcement: GLB 13977.1 Revised Standards for Authorization-related Chargebacks|
|[Dispute Rules Content Pack for Mastercard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-the-dispute-rules-content-pack-for-mastercard.md) 5.1.0|Transaction data: transit transaction type indicator values|Changed: Values on the Financial Transaction Authorization table match the current Mastercard specification. Value 02 reads Deferred retail like, and values 09 and 10 are available. For details, see [FSO Core Banking tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/fso-core-banking-tables.md) and the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/dispute-rules-content-pack-for-mastercard-rn.md).|Mastercard announcement: GLB 13373.2 Introducing Transit Transaction Type Indicators|

