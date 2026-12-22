---
title: Dispute Rules Content Pack for Mastercard release notes
description: Version history for the Dispute Rules Content Pack for Mastercard application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-fso-dispute-rules-content-pack-mastercard.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 8
breadcrumb: [ServiceNow Store - Financial Services version history release notes, ServiceNow Store version history release notes]
---

# Dispute Rules Content Pack for Mastercard release notes

Version history for the Dispute Rules Content Pack for Mastercard application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 5.4.0 - December 2026 \(Australia\)**
    -   New:
        -   Added new chargeback eligibility rules:
            -   Mastercard 4808 CAT 3 Devices: a 90-day timeframe rule and a transit aggregated rule.
            -   Mastercard 4837 and 4870: new rules, including 4870 Maestro ATM Europe and non-China cases not reported as counterfeit.
            -   Mastercard 4871: new contactless and PIN-preferring terminal rules.
            -   Mastercard 4853: staged digital wallet rule for Refund Not Processed, and new Travel and Entertainment Services rules for automated fuel dispensers, cash disbursement, Brazil domestic and payment service providers.
            -   Mastercard 4834 Unreasonable Amount: new rules for cards or merchants outside the EEA, Gibraltar and the UK, and for PIN authentication.
        -   Added a "Dispute Intake" input to the Mastercard 4834 Cardholder Debited More than Once rules, so they can use the customer's questionnaire answers.
    -   Changed:
        -   Updated the Mastercard 4808 authorization chargeback eligibility rules for the Q4 2026 release:
        -   Rules now read the new Mastercard processing code on the transaction.
            -   Updated the Taiwan domestic rule and the non-India transit aggregated rule.
            -   Refined several eligibility messages.
        -   Updated the Mastercard 4834 eligibility rules across all nine reason code tabs:
            -   Cardholder Debited More than Once
            -   Transaction Amount Differs
            -   Cash Not Properly Provided from Cash-Back
            -   ATM Funds Not Dispensed
            -   Charges for Loss, Theft, or Damages
            -   Currency Errors
            -   Improper Merchant Surcharge
            -   Unreasonable Amount
            -   Merchant Refund Correcting Error
        -   The updates cover the 90-day and 120-day time frames and Maestro handling, plus clearer messages.
        -   Updated the Mastercard 4853 cardholder dispute eligibility rules:
            -   The rules now use the new Mastercard processing code, digital wallet identifier and cardholder present data on the transaction, instead of the authorization fields.
            -   Several eligibility messages were updated to the approved wording.
        -   Updated the Mastercard 4837, 4849, 4870 and 4871 fraud eligibility rules with refined conditions and messages. They now use the new transaction fields for cardholder present data, chip data and processing code.
    -   Fixed:
        -   Mastercard 4808 CAT 3 Devices cases now get an eligibility result and a dispute task. Before, an error in the gratuity calculation stopped these cases from getting either.
        -   The Mastercard 4834 Merchant Refund Correcting Error rule now ignores the disputed transaction when it looks for the latest refund, and measures the 90-day time frame from that refund's processing date.
        -   The Mastercard 4808 Expired Chargeback Protection Period rule now calculates the days between the credit voucher and the authorization date from the refund's authorization date. It also requires the account to be active as of the transaction date.
        -   Fixed spacing in a Mastercard 4837 message and a condition in a Mastercard 4853 gambling and payment rule.
    -   Removed:
        -   Removed outdated eligibility rules:
            -   4834 third-party travel payment rule and its related input.
            -   4837 MAP commercial payments account rule.
            -   4849 MAP commercial payments account rule.
            -   Six outdated 4870 rules.
            -   Six outdated 4871 rules.
            -   "Days until Mastercard rule effective date" input on 4871.
        -   Removed the unused gratuity percentage input from the 4808 CAT 3 Devices rules.
-   **Version 5.3.2 - November 2026**
    -   Changed:
        -   The Mastercard chargeback eligibility checks now follow Mastercard's Q4 2026 rules for reason codes 4837 \(No Cardholder Authorization\), 4849 \(Questionable Merchant Activity\), 4853 \(Credit Posted as a Purchase\), 4870 \(Chip Liability Shift\), and 4871 \(Chip/PIN Liability Shift\). The reasons shown to agents when a dispute isn't eligible have been reworded to match.
        -   For Colombian disputes under reason codes 4870 and 4871, eligibility now depends on the agent's answer to the new intake question about a payment reversion claim filed under Colombian law. It no longer relies on country and currency codes.
        -   Under reason code 4837, the rules for emergency cash, Maestro chip, PIN or device verification, and the 120-day filing window have been updated. Two of its fraud type checks now read the fraud type the agent enters at dispute intake.
        -   Under reason code 4853, a dispute is now flagged when the disputed amount is more than twice the transaction amount. Before, it was flagged whenever the amount wasn't exactly twice.
    -   Fixed: Under reason codes 4837 and 4849, the fraud report check was backwards: it acted on disputes that had a fraud report instead of those missing one. The check is now correct.
    -   Removed: Three eligibility checks no longer apply under Mastercard's Q4 2026 rules and have been removed: the "coercion claim not substantiated" check \(4849\), one check under 4837, and the chip liability shift check under 4871.
-   **Version 5.2.2 - October 2026**
    -   New: Added a fraud chargeback count \(before authorization date\) as a new ineligibility condition for Mastercard Chip Liability Shift rules RC 4870 and RC 4871, so disputes with two or more prior fraud chargebacks on the same sold product are automatically declined.
    -   Changed
        -   Updated the RC 4871 Chip Liability Shift rule so that a chargeback is ineligible when it was NOT raised within 3 days of the fraud report \(correcting a logic inversion\), and requires a fraud report reference to be present.
        -   Updated the decline reason message for RC 4871 and RC 4870 to include the "fraud" qualifier, aligning with the Mastercard guide Q3 2026 wording.
        -   Updated the RC 4853 decision table condition and reason message for the MCC and voucher condition.
    -   Fixed
        -   Mastercard chargeback-eligibility subflows \(RC 4808, RC 4837, RC 4849, RC 4870, RC 4871\) now execute in the requesting user's security context instead of as the System user, resolving a permissions issue that allowed bypassing ACL checks during eligibility evaluation.
        -   Corrected a broken function reference in the RC 4870 and RC 4871 Chip Liability Shift subflows where the fraud chargeback count script was calling a renamed function, causing the calculation to fail.
-   **Version 5.1.1 - September 2026**

    Changed: Updated internal application components to support ongoing platform enhancements

-   **Version 4.2.0 - July 2026 \(Zurich\)**
    -   New:
        -   Added Mastercard chargeback eligibility rules for cardholder disputes, covering reason codes RC 4854 and RC 4853 variants \(GOSWEN, GOS, TESNR\).
        -   Added Mastercard chargeback eligibility rules for processing errors under reason code RC 4834 \(TAD, CE, and MRCERICCEXL\).
        -   Added decision-table rules to evaluate authorization transactions.
    -   Changed: Refined existing Mastercard chargeback rules across multiple cardholder-dispute reason codes \(ADD, IDORT, CDORT, CG, DGP, RNP, RPAP, Timeshares, NOSHC, TDNC\), including clearer rule names.
-   **Version 4.1.0 - June 2026 \(Zurich\)**
    -   Changed:
        -   Updated the ineligibility reason for Mastercard reason code 4871 \(Chip Liability Shift - Lost/Stolen/Never Received Issue Fraud\) to clarify that this reason code is not applicable for transactions reported as lost, stolen, or never received to the fraud and loss database within three days of the chargeback date, in accordance with Mastercard's fraud and loss database reporting requirements.
        -   Refined decision table rules and subflow logic for Mastercard reason code 4871 to ensure accurate eligibility determination based on updated Mastercard guidelines.
-   **Version 4.0.1 - May 2026 \(Zurich\)**
    -   New:
        -   Added Mastercard chargeback eligibility rules for Reason Code 4808 - RANO \(Request Authorization Not Obtained\) in the Authorization dispute category, helping determine when chargebacks can be filed for unauthorized transactions
        -   Added Mastercard chargeback eligibility rules for Reason Code 4808 - SIXCAID \(Subsequent Installment Charges After Account Identification\) in the Authorization dispute category for contactless transit transactions and other scenarios
        -   Added Mastercard chargeback eligibility rules for Reason Code 4808 - TFRR \(Transaction Fraud Reporting Requirement\) in the Authorization dispute category
        -   Added Mastercard chargeback eligibility rules for Reason Code 4808 - CAT3D \(Category 3 Devices\) in the Authorization dispute category with enhanced conditions for device-based transactions
        -   Added Mastercard chargeback eligibility rules for Reason Code 4808 - ECPP \(EMV Chip and PIN Processing\) in the Authorization dispute category
        -   Added Mastercard chargeback eligibility rules for Reason Code 4853 - Failed Travel for Intra-EEA and Domestic European transactions
        -   Added Mastercard chargeback eligibility rules for Fraud dispute category covering multiple reason codes:
            -   Reason Code 4870 \(Chip Liability Shift\)
            -   Reason Code 4871 \(Chip/PIN Liability Shift\)
            -   Reason Code 4837 \(No Cardholder Authorization\)
            -   Reason Code 4849 \(Questionable Merchant Activity\)
-   **Version 3.1.0 - March 2026**
    -   New:
        -   Added L1 &amp; L2 questions for RC 4808 Stand-in or X-Code Approval after Issuer Decline.
        -   Added Mastercard Chargeback eligibility rules for RC 4834 - Cash was not properly provided.
        -   Added L1 &amp; L2 questions for RC 4834 - Cash was not properly provided from either a Purchase with Cash Back transaction or a Cash Back transaction without an Accompanying Purchase.
    -   Changed:
        -   Updated Mastercard 4834 chargeback eligibility conditions for TAD.
        -   Updated L2 questionnaire mapping logic for Mastercard chargeback reason codes 4870/4871 based on card possession status.
        -   Updated L1 &amp; L2 decision table for the below Mastercard chargeback reason codes based on transactional data fields 'Response Code' and 'Processing Code'.
            -   RC4808
            -   RC 4834
        -   Updated 4834 Cash not properly provided from cash-back purchase or cash-back only transaction DT and Subflow Names.
    -   Fixed:
        -   Fixed missing RC 4834 prefix to an existing reason code message.
        -   Fixed chargeback eligibility logic for the Yes case in the relevant subflows.
-   **Version 3.0.0 - December 2025**
    -   New:
        -   Chargeback Eligibility Rules: Expanded Mastercard Chargeback eligibility rules for multiple reason codes.
        -   Decision Table Enhancements: Added new subflows, decision tables, and transaction count validation for specific dispute scenarios, enhancing automation and accuracy in dispute handling.
    -   Changed: Eligibility Rule Updates: Updated Mastercard Chargeback eligibility rules for various reason codes to reflect latest requirements, including changes to condition logic, input types, and message clarity.
    -   Fixed:
        -   Duplicate and Unused Conditions: Removed duplicate and unused conditions and files from decision tables, streamlining logic and reducing maintenance overhead.
        -   Processing Logic Issues: Fixed issues with processing code conditions, field mappings, and output results in subflows to ensure accurate and reliable system behavior.
-   **Version 2.3.0 - August 2025**

    New: As part of this release, Deny ACLs were introduced on the existing tables. These Deny ACLs will restrict access for unauthenticated users on CRUD operations.

-   **Version 2.2.0 - March 2025**
    -   Fixed: Fixed chargeback eligibility reason NULL issue for single result
    -   New: Added type filter for flows/subflows querying Dispute intake to query only Dispute Request type intake
-   **Version 2.1.0 - February 2025**

     Changed : Updated references of old questionnaire tables with new intake tables from Financial Services Card Operations. 

-   **Version 2.0.0 - November 2024**

    Changed: Updated references of old questionnaire tables with new intake tables from Card operations.

-   **Version 1.0.3 - October 2024**

    Updated: Enabled app visibility on store.

-   **Version 1.0.0 - August 2024**

    The application provides questionnaire for intake of dispute related information under various dispute categories as per Mastercard guidelines.. Embed auto-updated rules in yourdisputes process​


**Parent Topic:**[ServiceNow Store - Financial Services version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-fso-highlight.md)

