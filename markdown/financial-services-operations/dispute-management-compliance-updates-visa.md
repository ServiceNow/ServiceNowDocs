---
title: Visa compliance updates
description: Visa compliance changes in each store release include the reference documents, affected applications and versions, and what was added, changed, or retired.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/dispute-management-compliance-updates-visa.html
release: brazil
topic_type: concept
last_updated: "2026-12-08"
reading_time_minutes: 9
keywords: [compliance updates, Visa, IES, chargeback rules, dispute intake questionnaire, card network, dispute management]
breadcrumb: [Visa disputes reference, Dispute Management, Reference, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Visa compliance updates

Visa compliance changes in each store release include the reference documents, affected applications and versions, and what was added, changed, or retired.

Visa updates its dispute and chargeback rules regularly. For each store release, the following sections summarize the Visa changes delivered, the reference documents they're based on, and the applications they affect. Select a release notes link for the full details of these changes.

The newest store release appears first. Each release has these parts:

-   Release summary: impacted applications with versions, and reference documents.
-   Visa changes: the impacted feature, including any dispute intake questionnaire changes, and whether elements were added, changed, or retired.

## October 2026 store release: release summary

<table id="dispute-management-compliance-updates-visa-store-2026-10-summary-table"><tbody><tr><td>

Impacted applications

</td><td>

-   Financial Services Operations Integration with Visa, version 5.2.2

</td></tr><tr><td>

Visa reference documents

</td><td>

Latest Visa data field specifications. For details, see the [Financial Services Operations Integration with Visa release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/financial-services-operations-integration-with-visa-rn.md).

</td></tr></tbody>
</table>## October 2026 store release: Visa changes

|Application|Impacted feature|What has changed|Visa reference doc|
|-----------|----------------|----------------|------------------|
|[Financial Services Operations Integration with Visa](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-financial-services-operations-integration-with-visa.md) 5.2.2|Transaction data: processing code field|Changed: Choice values on the Financial Transaction table match the current Visa data field specifications. Existing values have refined labels, and new values are added. For details, see [FSO core banking tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/fso-core-banking-tables.md) and the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/financial-services-operations-integration-with-visa-rn.md).|IES Sheet 26.2 \(Revision 1 and 2\)|

## September 2026 store release: release summary

<table id="dispute-management-compliance-updates-visa-store-2026-09-summary-table"><thead><tr><th>

Detail

</th><th>

Information

</th></tr></thead><tbody><tr><td>

Impacted applications

</td><td>

-   Visa Spoke, version 3.1.0
-   Financial Services Operations Integration with Visa, version 5.1.1
-   Financial Services Card Operations, version 15.2.1
-   Dispute Rules Content Pack for Visa, version 7.1.1

</td></tr><tr><td>

Visa reference documents

</td><td>

Visa Interface Elements Specification \(IES\) Release 26.2, revisions 1 and 2, and the Visa Chargeback Guide dated April 18, 2026. For details, see the [Visa Spoke release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/visa-spoke-rn-static.md), the [Financial Services Operations Integration with Visa release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/financial-services-operations-integration-with-visa-rn.md), the [Financial Services Card Operations release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/financial-services-card-operations-rn.md), and the [Dispute Rules Content Pack for Visa release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/dispute-rules-content-pack-for-visa-rn-static.md).

</td></tr></tbody>
</table>## September 2026 store release: Visa changes

|Application|Impacted feature|What has changed|Visa reference doc|
|-----------|----------------|----------------|------------------|
|[Visa Spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/visa-spoke.md) 3.1.0|Transaction inquiry and dispute financial details|Added: Lookup actions return the **Virtual Account Number**, **Virtual Card Code**, and **Funding Account Number** for virtual card transactions. Transaction inquiry also accepts a **Funding Account Number** as search input. For details, see the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/visa-spoke-rn-static.md).|IES Sheet 26.2 \(Revision 1 and 2\)|
|[Visa Spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/visa-spoke.md) 3.1.0|Transaction details: 3-D Secure and Compelling Evidence 3.0|Added: Lookup actions return authentication, device, account login, shipping address, and order fields that support Compelling Evidence \(CE\) 3.0 liability-shift decisions. For details, see the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/visa-spoke-rn-static.md).|IES Sheet 26.2 \(Revision 1 and 2\)|
|[Visa Spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/visa-spoke.md) 3.1.0|Queues|Added: Queue responses include a **CE Indicator**, populated when an acquirer receives an incoming CE 3.0 dispute-rejected case. For details, see the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/visa-spoke-rn-static.md).|IES Sheet 26.2 \(Revision 1 and 2\)|
|[Visa Spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/visa-spoke.md) 3.1.0|Dispute response details|Changed: Response mapping covers the new **Reference Doc Summary** fields, including document type, billing and shipping address, and travel itinerary fields. For details, see the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/visa-spoke-rn-static.md).|IES Sheet 26.2 \(Revision 1 and 2\)|
|[Visa Spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/visa-spoke.md) 3.1.0|GMFP details|Changed: The **case stage and state description** field in GMFP detail lookups accepts up to 100 characters. For details, see the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/visa-spoke-rn-static.md).|IES Sheet 26.2 \(Revision 1 and 2\)|
|[Visa Spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/visa-spoke.md) 3.1.0|Transaction details: Authentication Program field|Retired: The **Authentication Program** field is removed from transaction detail lookups, per IES 26.2. There's no replacement. For details, see the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/visa-spoke-rn-static.md).|IES Sheet 26.2 \(Revision 1 and 2\)|
|[Financial Services Operations Integration with Visa](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-financial-services-operations-integration-with-visa.md) 5.1.1|Dispute questionnaire subflows|Changed: The **Submit Dispute Questionnaire** and **Look up Dispute Details Response Parser** spoke actions carry the new questionnaire fields. The **Name** field is no longer required, and **Key Factors** accepts up to 200 characters. For details, see the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/financial-services-operations-integration-with-visa-rn.md).|IES Sheet 26.2 \(Revision 1 and 2\)|
|[Financial Services Operations Integration with Visa](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-financial-services-operations-integration-with-visa.md) 5.1.1|Dispute intake questionnaire: Explain why credit presented does not apply question|Changed: Renamed to **Provide the Transaction Identifier\(s\) or Acquirer Reference Number\(s\) and the Transaction Date that the credit\(s\) was applied to and why the credit\(s\) does not resolve the Dispute**. For details, see [Dispute intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-intake-overview.md) and the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/financial-services-operations-integration-with-visa-rn.md).|IES Sheet 26.2 \(Revision 1 and 2\)|
|[Financial Services Operations Integration with Visa](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-financial-services-operations-integration-with-visa.md) 5.1.1|Dispute intake questionnaire: Certification that the merchant facilities were withdrawn question|Changed: Renamed to Certification that the facilities were withdrawn. For details, see [Dispute intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-intake-overview.md) and the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/financial-services-operations-integration-with-visa-rn.md).|IES Sheet 26.2 \(Revision 1 and 2\)|
|[Financial Services Card Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/fso-card-operations.md) 15.2.1|Dispute intake questionnaire: Date of the facilities were withdrawn question|Added: Displays after a Yes answer to Certification that the facilities were withdrawn. Supports RC 13.2 \(Cancelled Recurring Transaction\). For details, see [Dispute intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-intake-overview.md) and the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/financial-services-card-operations-rn.md).|IES Sheet 26.2|
|[Financial Services Card Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/fso-card-operations.md) 15.2.1|Dispute intake questionnaire: Date cardholder checked out from hotel question|Added: Displays for Not as Described \(RC 13.3\) or services disputes where the merchant has MCC 7011 or an MCC in the 3501–3856 hotel-chain range. For details, see [Dispute intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-intake-overview.md) and the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/financial-services-card-operations-rn.md).|IES Sheet 26.2|
|[Financial Services Card Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/fso-card-operations.md) 15.2.1|Dispute intake questionnaire: CE Transaction Details|Added: A read-back **CE Transaction Details** field that shows compelling-evidence transaction details when reviewing Visa dispute details. For details, see [Dispute intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-intake-overview.md) and the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/financial-services-card-operations-rn.md).|IES Sheet 26.2|
|[Financial Services Card Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/fso-card-operations.md) 15.2.1|Dispute intake questionnaire: price discrepancy question|Changed: The question Is the dispute due to the difference between the quoted price and the actual charges made by the merchant? is now used for consumer disputes under RC 13.3. A Yes answer marks the dispute ineligible for RC 13.3. For details, see [Dispute intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-intake-overview.md) and the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/financial-services-card-operations-rn.md).|IES Sheet 26.2|
|[Dispute Rules Content Pack for Visa](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-the-dispute-rules-content-pack-for-visa.md) 7.1.1|Chargeback rules: RC 10.4 \(Other Fraud – Card-Absent Environment\)|Changed: Updated fraud and address verification conditions, phased in by region from 2026 into 2027, plus new device fingerprint, login ID, and delivery address match conditions. For details, see [Visa disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/visa-disputes.md) and the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/dispute-rules-content-pack-for-visa-rn-static.md).|Visa Core Rules dtd 18 April 2026|
|[Dispute Rules Content Pack for Visa](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-the-dispute-rules-content-pack-for-visa.md) 7.1.1|Chargeback rules: RC 11.3 \(No Authorization/Late Presentment\)|Changed: Outdated timeframe conditions are removed, and country-specific processing windows and permitted authorization-to-clearing variances are added. For details, see [Visa disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/visa-disputes.md) and the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/dispute-rules-content-pack-for-visa-rn-static.md).|Visa Core Rules dtd 18 April 2026|
|[Dispute Rules Content Pack for Visa](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-the-dispute-rules-content-pack-for-visa.md) 7.1.1|Chargeback rules: RC 13.3 \(Not as Described or Defective Merchandise/Services\)|Added: A new condition marks a dispute ineligible when it's based on a price discrepancy. For details, see [Visa disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/visa-disputes.md) and the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/dispute-rules-content-pack-for-visa-rn-static.md).|Visa Core Rules dtd 18 April 2026|
|[Dispute Rules Content Pack for Visa](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-the-dispute-rules-content-pack-for-visa.md) 7.1.1|Chargeback documentation messages|Changed: Required-documentation messages for RC 12.6, 13.1, 13.2, 13.5, and 13.6 match the April 2026 Chargeback Guide wording. For details, see [Visa disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/visa-disputes.md) and the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/dispute-rules-content-pack-for-visa-rn-static.md).|Visa Core Rules dtd 18 April 2026|
|[Dispute Rules Content Pack for Visa](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-the-dispute-rules-content-pack-for-visa.md) 7.1.1|Transaction data|Added: 38 new Financial Transaction fields support the updated rules for RC 10.4 and 11.3. For details, see [FSO core banking tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/fso-core-banking-tables.md) and the [release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/dispute-rules-content-pack-for-visa-rn-static.md).|Visa Core Rules dtd 18 April 2026|

**Parent Topic:**[Visa disputes reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/visa-disputes-reference.md)

