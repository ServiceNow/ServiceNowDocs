---
title: Dispute Rules Content Pack for Mastercard release notes
description: Dispute Rules Content Pack for Mastercard supports the intake of dispute-related information under various dispute categories according to Mastercard guidelines.Stay current with Mastercard chargeback rules. This update refines chargeback eligibility conditions in the decision tables for reason codes \(RCs\) 4808, 4834, 4837, 4853, 4870, and 4871. It also adds ineligibility rules, such as rules for emergency cash advances and contactless transit aggregated transactions, and removes several ineligibility rules, including the Commercial Payments Account rule.Stay current with Mastercard chargeback rules. Fraud chargeback eligibility conditions are refined in decision tables for reason codes \(RCs\) 4837, 4870, and 4871. Ineligibility rules are added for RC 4870 and RC 4871, and several ineligibility rules are removed, including the Commercial Payments Account rule.Maintain compliance with the latest Mastercard chargeback rules. This release adds new transactional data field values for Mastercard authorization processing and refines the chargeback eligibility conditions in the decision tables for reason codes \(RCs\) 4853, 4870, and 4871.Maintain compliance with the latest Mastercard chargeback rules. This release updates fraud and authorization dispute assessments to align with Mastercard's October 2026 rule changes, adds support for transit transaction types, and introduces time-based rule evaluation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/dispute-rules-content-pack-for-mastercard-rn.html
release: brazil
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 19
keywords: [Mastercard disputes, chargeback rules, dispute management, Mastercard, chargeback, dispute rules, fraud, reason codes, chip liability shift, contactless, authorization, cardholder dispute, Mastercard, chargeback, dispute rules, fraud, reason codes, chip liability shift, contactless, Mastercard, chargeback, dispute rules, fraud, reason codes, transaction data, Mastercard, chargeback, dispute rules, fraud, authorization, transit transactions]
breadcrumb: [Financial Services Operations release notes, Product release notes]
---

# Dispute Rules Content Pack for Mastercard release notes

Dispute Rules Content Pack for Mastercard supports the intake of dispute-related information under various dispute categories according to Mastercard guidelines.

## About Dispute Rules Content Pack for Mastercard

Dispute Rules Content Pack for Mastercard enables you to manage and resolve Mastercard disputes, determine chargeback eligibility based on Mastercard rules, and categorize disputes using predefined criteria for accurate processing.

See  for more information.

## Activation and other requirements

-   **Activation information**

    Install Dispute Rules Content Pack for Mastercard from the ServiceNow Store. Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html). to install it on your instance.

-   **Additional requirements**

    Requires Financial Services Card Operations \(sn\_bom\_credit\_card\).


**Parent Topic:**[Financial Services Operations release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/financial-services-operations-rn-landing.md)

## Version 5.4.0

Stay current with Mastercard chargeback rules. This update refines chargeback eligibility conditions in the decision tables for reason codes \(RCs\) 4808, 4834, 4837, 4853, 4870, and 4871. It also adds ineligibility rules, such as rules for emergency cash advances and contactless transit aggregated transactions, and removes several ineligibility rules, including the Commercial Payments Account rule.

### What's changed

-   **Updated Mastercard chargeback ineligibility decision table for Chip Liability Shift-Lost/Stolen/Never Received Issue \(NRI\) Fraud \(RC 4871\)**

    Ineligibility conditions are refined for these rules:

    -   Fraud report. The rule no longer applies a three-day reporting window.
    -   Technical fallback
    -   Contactless
    -   Service code
    -   ATM
    -   Counterfeit
    -   EMV chip and PIN
    -   CAT 2 and CAT 3
    -   PIN-preferring card. The rule now uses the PIN-preferring card answer from the dispute intake.
    -   PIN bypass. The rule no longer requires authorization response code 00.
    The reason text is updated for the fraud report, contactless, and service code rules.

    Four rules are added:

    -   Three rules for contactless transactions that check the cardholder verification method \(CVM\) limit
    -   One rule for transactions at hybrid terminals with a working PIN pad
    The fraud type checks now read the Mastercard fraud type that the dispute agent enters on the dispute intake record.

-   **Updated Mastercard chargeback ineligibility decision table for Chip Liability Shift \(RC 4870\)**

    Two rules are added:

    -   Maestro ATM transactions in Europe after the 90-day chargeback time frame
    -   Transactions outside Mainland China that weren't reported as counterfeit
    Ineligibility conditions are refined for these rules:

    -   Technical fallback. The rule no longer covers cash back transactions or requires authorization response code 00.
    -   Contactless. The rule no longer covers cash back transactions or requires authorization response code 00.
    -   EMV chip. The rule no longer requires authorization response code 00.
    -   Service code
    -   Counterfeit
    -   Europe ATM technical fallback. The rule now also applies when a counterfeit card was used.
    -   Mainland China domestic transactions. The rule now applies to all Mainland China domestic transactions, not only preauthorized transactions, and no longer requires the counterfeit fraud type.
    The reason text is updated for the counterfeit, Europe ATM technical fallback, and Mainland China rules.

-   **Updated Mastercard chargeback ineligibility decision table for No Cardholder Authorization \(RC 4837\)**

    Ineligibility conditions are refined for these rules:

    -   Face-to-face Maestro chip transactions in Europe
    -   CAT Level 2 and CAT Level 3 terminals
    -   Automated fuel dispenser transactions
    -   Taiwan domestic transactions
    -   PIN or consumer device cardholder verification method \(CDCVM\) transactions. The rule no longer requires authorization response code 00.
    -   France and Ireland intracountry Maestro transactions with an invalid card validation code 2 \(CVC2\). The rule no longer requires authorization response code 00.
    The reason text is unchanged.

-   **Updated Mastercard chargeback ineligibility decision tables for Cardholder Dispute \(RC 4853\)**

    Ineligibility conditions are refined for these rules:

    -   Payment transactions, in all RC 4853 decision tables. The rule now also identifies payment and gambling transactions by program registration ID. It no longer checks merchant category codes \(MCCs\) or the dispute intake answer about purchased value or assets that didn't appear in the account.
    -   Netherlands domestic Maestro face-to-face transactions, in the Goods or Services Not Provided decision table
    Five rules are added:

    -   In the **Mastercard 4853 - Travel/Entertainment Services Cancelled/Returned and Credit Not Processed** decision table, four rules that the other RC 4853 decision tables already use: automated fuel dispenser transactions outside Europe, cash disbursements, Brazil domestic transactions with MCC 9211, and Business Payment Service Provider \(BPSP\) transactions
    -   In the **Mastercard 4853 - Credit Not Processed** decision table, a rule for staged digital wallet transactions when the dispute intake indicates a purchase of value or assets for gambling, investment, or similar purposes
    The reason text of several rules is reworded to match the current Mastercard wording. The meaning of the reason text doesn't change.

-   **Updated Mastercard chargeback ineligibility decision tables for Authorization-related Chargeback \(RC 4808\)**

    Rules are added or refined for these transactions:

    -   Emergency cash advances. The rule is added to all five RC 4808 decision tables.
    -   Contactless transit aggregated transactions presented in clearing within 14 calendar days of the first contactless tap
    -   India domestic contactless transit aggregated transactions presented in clearing within four calendar days of the first contactless tap
    Ineligibility conditions are refined for these rules:

    -   Payment transactions in the Expired Chargeback Protection Period decision table. The rule now also covers transactions presented exactly one calendar day after the authorization approval.
    -   Taiwan domestic in-flight transactions
    -   Stand-in or X-Code approvals. The rule no longer applies to card-present or Maestro transactions.
    -   Transit first ride claims. The rule is reversed: it now applies when the transit transaction type indicator isn't 08, instead of when it is 08.
    -   CAT 3 devices. The rule for transactions with an active PAN now also covers the Europe region service code, magnetic stripe, and MCC checks, which were separate rules before this release.
    -   Gratuity tolerance
    -   Greece domestic installments
    -   Preauthorizations
    -   Seven-day rule. In the Expired Chargeback Protection Period decision table, the rule now excludes payment, refund, and transit aggregated transactions.
    -   Refunds in the Expired Chargeback Protection Period decision table. The time frame is now measured against the refund's authorization date instead of the disputed transaction's.
    -   Account status in the Expired Chargeback Protection Period decision table. The rule now uses the dispute intake answer for the account status as of the transaction date.
    -   Chargeback time frame
    The reason text of several rules is updated to name the RC 4808 subcategory.

-   **Updated Mastercard chargeback ineligibility decision tables for Point of Interaction Error \(RC 4834\)**

    Ineligibility rules are refined or added in these RC 4834 decision tables:

    -   **Mastercard 4834 - Currency Errors**. The correct currency rule now uses the currency that the dispute agent enters on the dispute intake.
    -   **Mastercard 4834 - Merchant Refund Correcting Error Resulted in Cardholder Currency Exchange Loss**. The 90-day time frame now runs from the latest matching refund, and the disputed transaction isn't counted as a refund.
    -   **Mastercard 4834 - Improper Merchant Surcharge \(Canada, Intra-European and Inter-European transactions only\)**. The improper surcharge rule is no longer limited to Canada, and a rule is added. The time frame rules now apply only when both the delivery date and the central processing date are past the time frame.
    -   **Mastercard 4834 - Unreasonable Amount \(EEA, Gibraltar, United Kingdom\)**. Three rules are added.
    -   **Mastercard 4834 - Cardholder Debited More than Once for the Same Goods or Services**. The duplicate transaction rule now uses the dispute intake answers about the account number and other transactions at the same merchant.
    -   **Mastercard 4834 - Transaction Amount Differs**
    -   **Mastercard 4834 - Cash Not Properly Provided from Cash-Back Purchase or Cash-Back Only Transaction**. The Europe ATM rule now covers cards billed in any European currency, not only euros.
    -   **Mastercard 4834 - ATM Funds Not Dispensed**. The time frame rule now applies only to cards issued in Europe, and a rule for Nigeria domestic On-Us transactions is added.
    -   **Mastercard 4834 - Charges for Loss, Theft, or Damages**. The 90-day rule now excludes Maestro transactions, and the 120-day rule covers all Maestro products.
    The Commercial Payments Account rule is refined in the Improper Merchant Surcharge, Unreasonable Amount, and Charges for Loss, Theft, or Damages decision tables.

    The reason text of several rules is updated to match the current Mastercard wording.


### What's deprecated or removed

-   **Removed Mastercard chargeback ineligibility rules \(RC 4837, RC 4849, RC 4870, and RC 4871\)**

    The following ineligibility rules are removed. Disputes that matched them are no longer ineligible on that basis:

    -   The Commercial Payments Account rule, from the RC 4837, RC 4849, RC 4870, and RC 4871 decision tables. There's no replacement for this rule.
    -   From the RC 4870 decision table: the Consumer-Presented QR rule and three Mainland China rules now covered by the refined Mainland China rules. Also removed is the rule for transactions outside Mainland China with a non-EMV chip card.
    -   From the RC 4871 decision table: the previous contactless rule and four hybrid terminal PIN pad rules, which the new contactless and hybrid terminal rules replace.
    The removals apply to new and existing installations.

-   **Retired Mastercard rule effective date input \(RC 4837, RC 4849, RC 4870, and RC 4871\)**

    The **days\_until\_mastercard\_rule\_effective\_date** decision input, added in Version 5.1.0, is retired from the RC 4837, RC 4849, RC 4870, and RC 4871 decision tables. If you reference the input in a customization, update the reference.

-   **Removed Mastercard chargeback ineligibility rules for Authorization-related Chargeback \(RC 4808\)**

    In the five RC 4808 decision tables, 45 ineligibility rules are removed. Disputes that matched them are no longer ineligible on that basis. The removed rules cover:

    -   CAT 3 devices
    -   Preauthorized transactions
    -   Refunds
    -   Accounts in good standing
    -   Authorization chargeback protection periods
    -   Authorization that was properly obtained or not required
    -   Approvals online by the issuer, offline by the chip, through Stand-In, or by X-Code
    -   Card-present transactions and transactions authorized on the first attempt
    -   Declined contactless transit and transit debt recovery transactions
    The Expired Chargeback Protection Period decision table keeps its own versions of several of these rules.

    The **gratuity\_percentage** decision input is also removed from the **Mastercard 4808 - CAT 3 Devices** decision table. No rule in the table used it. If you reference the input in a customization, update the reference.

    The removals apply to new and existing installations.

-   **Removed Mastercard chargeback ineligibility rules for Point of Interaction Error \(RC 4834\)**

    The following ineligibility rules are removed. Disputes that matched them are no longer ineligible on that basis:

    -   From the **Mastercard 4834 - Cardholder Debited More than Once for the Same Goods or Services** decision table: the third-party travel payment rule
    -   From the **Mastercard 4834 - Improper Merchant Surcharge \(Canada, Intra-European and Inter-European transactions only\)** decision table: the 90-day rule based on the delivery date only, which the refined 90-day rule replaces
    -   From the **Mastercard 4834 - Charges for Loss, Theft, or Damages** decision table: the rule for disputes where the cardholder wasn't billed for loss, theft, or damage
    These decision inputs are also removed. If you reference them in a customization, update the reference:

    -   **did\_the\_merchant\_accept\_third\_party\_travel\_payment**, from the **Mastercard 4834 - Cardholder Debited More than Once for the Same Goods or Services** decision table
    -   **charged\_more\_than\_once\_for\_a\_transaction** and **did\_cardholder\_provide\_declined\_cancelled\_receipt**, from the **Mastercard 4834 - ATM Funds Not Dispensed** decision table

## Version 5.3.2

Stay current with Mastercard chargeback rules. Fraud chargeback eligibility conditions are refined in decision tables for reason codes \(RCs\) 4837, 4870, and 4871. Ineligibility rules are added for RC 4870 and RC 4871, and several ineligibility rules are removed, including the Commercial Payments Account rule.

### What's changed

-   **Updated Mastercard chargeback ineligibility decision table for Chip Liability Shift-Lost/Stolen/Never Received Issue \(NRI\) Fraud \(RC 4871\)**

    The **Mastercard 4871 - Chip Liability Shift-Lost/Stolen/Never Received Issue \(NRI\) Fraud** decision table is updated. The ineligibility conditions are updated for these rules:

    -   Fraud report: A dispute is ineligible when the fraud type is 00, 01, or 02 and no fraud report ID is present. The updated reason text states that the transaction was not reported as lost, stolen, or never received in the Fraud and Loss Database. It also covers transactions not reported at all. The previous reason text referred to a report made outside the three-day reporting window.
    -   Technical fallback: The rule applies when the PAN entry mode is 01, 79, or 80, or when the card data input mode is 6 or B.
    -   Contactless: The rule applies when the PAN entry mode is 07 or 91, or the card data input mode is A or M. The rule also applies when the Quick Payment Service \(QPS\) indicator is I or the authentication capability is 1. The updated reason text states that RC 4871 doesn't apply to a contactless transaction within the cardholder verification method \(CVM\) limit at a POS terminal. The terminal must support online PIN verification and have a working PIN pad.
    -   Service code: The rule applies when the service code starts with 0, 1, 3, 4, 5, 7, 8, or 9 and the transaction isn't a Mainland China domestic transaction. The reason text is updated.
    -   ATM: The rule applies to transactions with merchant category code \(MCC\) 6011 or transaction category code Z.
    -   Counterfeit: The rule applies to fraud type 04 when the service code starts with 2 or 6.
    -   Other refined conditions: The conditions for EMV chip and PIN transactions, CAT 2 and CAT 3 terminals, PIN-preferring cards, and PIN bypass are also refined. The PIN bypass rule no longer requires authorization response code 00.
    New rules check contactless transactions against the cardholder verification method \(CVM\) limit and cover transactions at hybrid terminals made with PIN-preferring cards. The fraud type checks read the Mastercard fraud type that the dispute agent enters on the dispute intake record.

-   **Updated Mastercard chargeback ineligibility decision table for Chip Liability Shift \(RC 4870\)**

    The **Mastercard 4870 - Chip Liability Shift** decision table is updated. Two rules are added:

    -   A Maestro ATM transaction with a customer located in Europe is ineligible after the 90-day chargeback timeframe from the central site business date has elapsed.
    -   For transactions that aren't Mainland China transactions, a dispute is ineligible when the transaction wasn't reported as counterfeit or wasn't reported at all.
    The reason text for Mainland China domestic transactions states that RC 4870 doesn't apply when the transaction is processed with a counterfeit card at a hybrid POS terminal, processed with a validly issued People's Bank of China \(PBoC\) chip card, or not fraud-reported or not classified as counterfeit. Before this release, the reason text covered counterfeit cards at a hybrid POS terminal or at any terminal other than an ATM.

    Conditions are also refined for several existing rules. Two rules apply when either the PAN entry mode or the card data input mode matches, one rule no longer requires authorization response code 00, and the reason text changes for four rules.

-   **Updated Mastercard chargeback ineligibility decision table for No Cardholder Authorization \(RC 4837\)**

    **Mastercard 4837 - No Cardholder Authorization** decision table. The reason text is unchanged.

    -   Face-to-face Maestro chip transactions in Europe: The rule now evaluates the cardholder present data, the card present data, the card data input mode \(A, B, C, F, or M\), and the card data input capability \(anything other than 2\), instead of the PAN entry mode and the capability indicator.
    -   CAT Level 3 terminals: The rule applies when the card data input mode isn't 2 or B.
    -   Counterfeit transactions at CAT Level 2 terminals: The rule applies when the card data input mode is B, C, or F.
    -   Automated fuel dispenser transactions: The rule applies when the card data input mode is 2, A, B, C, F, or M and the card data input capability is M, C, D, or 5. It no longer checks the CAT level, PAN entry mode, or capability indicator.
    -   Taiwan domestic transactions at CAT Level 2 terminals: The rule applies when the card data input mode is C, M, or F.
    -   Two rules no longer require authorization response code 00.

### What's deprecated or removed

-   **Removed Mastercard chargeback ineligibility rules \(RC 4837, RC 4849, RC 4870, and RC 4871\)**

    The following ineligibility rules are removed. Disputes that previously matched them are no longer ineligible on that basis:

    -   The Commercial Payments Account rule is removed from the **Mastercard 4837 - No Cardholder Authorization**, **Mastercard 4849 - Questionable Merchant Activity**, **Mastercard 4870 - Chip Liability Shift**, and **Mastercard 4871 - Chip Liability Shift-Lost/Stolen/Never Received Issue \(NRI\) Fraud** decision tables. Version 5.1.0 limited this rule to the period before the Mastercard rule effective date of October 23, 2026. There is no replacement for this rule.
    -   The **Mastercard 4870 - Chip Liability Shift** decision table no longer includes the QR code transaction rule or the separate rule for Mainland China domestic transactions with PBoC chip cards. The PBoC chip card case is part of the Mainland China domestic transaction rule.
    -   The **Mastercard 4871 - Chip Liability Shift-Lost/Stolen/Never Received Issue \(NRI\) Fraud** decision table no longer includes the previous contactless rule or four rules for hybrid terminals with PIN pads. For the new contactless and hybrid terminal rules, see the RC 4871 entry under What's changed.
    The removals apply to new and existing installations.

-   **Retired Mastercard rule effective date input \(RC 4837, RC 4849, RC 4870, and RC 4871\)**

    The **days\_until\_mastercard\_rule\_effective\_date** decision input, added in Version 5.1.0, is retired. It's removed from the **Mastercard 4871 - Chip Liability Shift-Lost/Stolen/Never Received Issue \(NRI\) Fraud** decision table, and no rule in the **Mastercard 4837 - No Cardholder Authorization**, **Mastercard 4849 - Questionable Merchant Activity**, or **Mastercard 4870 - Chip Liability Shift** decision tables uses it anymore. If you reference the input in a customization, update the reference.


## Version 5.2.2

Maintain compliance with the latest Mastercard chargeback rules. This release adds new transactional data field values for Mastercard authorization processing and refines the chargeback eligibility conditions in the decision tables for reason codes \(RCs\) 4853, 4870, and 4871.

### What's new

-   **New choice values for Mastercard transactional data fields**

    Use the new **processing\_code** and **merchant\_advice\_code** choice values on the Financial Transaction Authorization table to align with the current authorization data requirements of Mastercard.

    **processing\_code** values:

    -   00 Purchase
    -   01 Withdrawal
    -   02 Debit Adjustment
    -   09 Purchase with Cash Back
    -   10 Visa Only. Account Funding
    -   17 Cash Disbursement
    -   18 Scrip Issue
    -   20 Purchase Return/Refund
    -   21 Deposit
    -   22 Credit Adjustment
    -   28 Payment Transaction
    -   30 Balance Inquiry
    -   40 Account Transfer
    -   90 Reserved for Future Use
    -   91 PIN Unblock
    -   92 PIN Change
    **merchant\_advice\_code** values:

    -   01 New account information available
    -   02 Cannot approve at this time, try again later
    -   03 Do not try again
    -   04 Token requirements not fulfilled for this token type
    -   05 Negotiated value not approved
    -   06 Original Transaction Approved
    -   07 Original Transaction Declined
    -   08 Original Transaction Approval Status Unknown
    -   21 Payment Cancellation
    -   22 Merchant does not qualify for product code
    -   24 Retry after 1 hour
    -   25 Retry after 24 hours
    -   26 Retry after 2 days
    -   27 Retry after 4 days
    -   28 Retry after 6 days
    -   29 Retry after 8 days
    -   30 Retry after 10 days
    -   40 Consumer non-reloadable prepaid card
    -   41 Consumer single-use virtual card number
    -   42 Sanctions score limit exceeded
    -   43 Consumer multi-use virtual card number
    -   44 Processing in progress
    -   blank \(no value\) Retry with PIN
    -   90 Issuer decisioned
    -   99 Mastercard decisioned

### What's changed

-   **Updated Mastercard chargeback ineligibility decision tables for fraud \(RC 4870 and RC 4871\)**

    The ineligibility condition for RC 4871 \(Chip Liability Shift, Lost, Stolen, or Never Received Issue \(NRI\) Fraud\) in the **Mastercard 4871 - Chip Liability Shift-Lost/Stolen/Never Received Issue \(NRI\) Fraud** decision table reverses the comparison for the fraud-report timing window. Before this release, a dispute was ineligible when it was raised fewer than three days after the transaction was reported lost, stolen, or never received in the fraud and loss database. A dispute is ineligible when it is raised more than three days after the report. The condition also requires a fraud report ID to be present; this requirement is unchanged. The associated chargeback ineligibility reason text is updated to match the current wording in the Mastercard Chargeback Guide.

    The **Mastercard 4870 - Chip Liability Shift** and **Mastercard 4871 - Chip Liability Shift-Lost/Stolen/Never Received Issue \(NRI\) Fraud** decision tables each change the ineligibility condition for repeat fraud chargebacks on the same Mastercard card account. Before this release, a dispute was ineligible when the **Chargeback transactions count** was three or more. The count included chargebacks under RC 4837, RC 4870, or RC 4871, regardless of when they were submitted. The condition uses a new input, **Fraud CB count before auth date**, and a dispute is ineligible when the count is two or more. The new count includes only chargebacks that were submitted before the authorization date of the disputed transaction. The chargeback ineligibility reason text in both decision tables is updated to specify fraud chargebacks.

-   **Updated Mastercard chargeback ineligibility decision table for Refund Not Processed \(RC 4853\)**

    The **Mastercard 4853 - Credit Not Processed** decision table adds a condition to the ineligibility rule for RC 4853 \(Refund Not Processed\). Before this release, a dispute was ineligible when the transaction had one of the merchant category codes \(MCCs\) 3000 through 3999, 4411, 4511, 4722, 6513, 7011, 7512, 7519, or 7922. The MCC list is unchanged. A dispute with one of these MCCs is ineligible only when the merchant provided a voucher for future use and disclosed it in its terms and conditions. The new condition checks that the answer to the merchant voucher question in the dispute questionnaire is Yes. The chargeback ineligibility reason text is updated to describe the voucher condition.


## Version 5.1.0

Maintain compliance with the latest Mastercard chargeback rules. This release updates fraud and authorization dispute assessments to align with Mastercard's October 2026 rule changes, adds support for transit transaction types, and introduces time-based rule evaluation.

### What's new

-   **New data field for Mastercard transit chargeback eligibility rules**

    Assess transit chargeback eligibility using the transit transaction type indicator on the Financial Transaction table. The field is sourced from the **transitProgramCode** field of the Mastercard clearing API and supports Mastercard-defined values 01 through 10.

-   **New input variable for Mastercard chargeback ineligibility rule assessment decision tables**

    Evaluate chargeback ineligibility conditions against a fixed Mastercard rule effective date without editing decision tables. The **days\_until\_mastercard\_rule\_effective\_date** parameter calculates the number of days until the rule takes effect. The parameter is used as a decision input across the reason code \(RC\) 4808 Authorization and RC 4837, RC 4849, RC 4870, and RC 4871 Fraud decision tables.


### What's changed

-   **Updated Mastercard chargeback ineligibility rules for fraud**

    Ineligibility rule conditions are updated for the following reason codes:

    -   RC 4837 \(No Cardholder Authorization\)
    -   RC 4849 \(Questionable Merchant Activity\)
    -   RC 4870 \(Chip Liability Shift\)
    -   RC 4871 \(Chip Liability Shift, Lost, Stolen, or Never Received Issue \(NRI\) Fraud\)
    The Mastercard Commercial Payments Account ineligibility condition and its associated formula apply only until the Mastercard rule effective date of October 23, 2026. The same condition applies across all four reason codes. The chargeback ineligibility reason text for RC 4849 is also updated to match the wording in the Mastercard Chargeback Guide.

-   **Updated Mastercard chargeback ineligibility rules for authorization**

    Ineligibility rule conditions are added or updated for the following RC 4808 Authorization sub-categories:

    -   Required Authorization Not Obtained \(RANO\). A new ineligibility condition applies to automated fuel dispenser transactions under merchant category code 5542 in Japan. The condition applies to transactions up to JPY 15,000 at CAT 1, CAT 2, and CAT 6 terminals. This condition takes effect after October 23, 2026.
    -   Transit First Ride Risk Framework Claims \(TFRR\) and Transit First Ride Issuer Liability Framework Claims \(FRIL\). Two conditions and their associated formula read the transit transaction type indicator from the Financial Transaction table instead of the Financial Transaction Authorization table.
-   **Transit transaction type indicator values**

    The transit transaction type indicator values on the Financial Transaction Authorization table match the current Mastercard specification. Value 02 reads Deferred retail like, and values 09 and 10 are available for selection.


