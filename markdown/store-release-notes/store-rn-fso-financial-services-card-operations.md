---
title: Financial Services Operations release notes
description: Version history for the Financial Services Operations Financial Services Card Operations on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-fso-financial-services-card-operations.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 20
breadcrumb: [ServiceNow Store - Financial Services version history release notes, ServiceNow Store version history release notes]
---

# Financial Services Operations release notes

Version history for the Financial Services Operations Financial Services Card Operations on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 14.5.0 - December 2026 \(Australia\)**
    -   New: Added a daily count of Visa dispute cases to usage analytics, so teams can track dispute volume over time.
    -   Fixed:
        -   Disputes of $5,000 or less now get the outcome "Outgoing arbitration unsuccessful" when the case filing response is Unresolved. Before, the Outcome field stayed blank because the "Create appeal" field is not shown for smaller disputes.
        -   The Mastercard "Reason for filing" rule no longer affects Visa dispute tasks. Before, the field could be hidden and optional on Visa tasks, and any value already entered was cleared.
        -   Visa dispute investigations now follow the right path after the customer's decision, because the conditions in that step were corrected.
-   **Version 15.5.0 - December 2026**
    -   New: Added usage analytics counts for Card Disputes: a daily count of dispute cases, and total dispute case counts reported separately for instances with and without the Visa integration.
    -   Changed:
        -   Added an instruction line under the "Fill additional transaction questions" step of the Card dispute playbook, so users know what to do at that step.
        -   Restricted who can edit dispute amounts and chargeback details on Card Disputes tasks. Dispute agents can now change refund, dispute, fee, interest, and write-off amounts only while the task is active and no approval is pending or complete. Before, these could be changed directly and skip the manager approval flow.
    -   Fixed:
        -   When the customer's decision is made on a Visa dispute investigation, the flow now follows the correct path, because the conditions in that step were corrected.
        -   The Visa collaboration field rules now also apply when a dispute is in the "Awaiting External Info" state.
        -   Disputes of $5,000 or less now get the outcome "Outgoing arbitration unsuccessful" when the case filing response is Unresolved. Before, the Outcome field stayed blank.
        -   The Mastercard "Reason for filing" rule no longer affects Visa dispute tasks. Before, the field could be hidden and optional on Visa tasks, and any value already entered was cleared.
        -   Transaction Inquiry requests now return their status and error message correctly. Before, the inquiry could succeed but show an empty status and an "Unexpected parameter" error.
        -   Form error messages from field changes no longer show twice on the dispute widgets.
        -   On the Submit Dispute step of dispute intake, submitting without accepting the disclaimer now highlights the unchecked box with a clear message. The message clears once the box is checked.
        -   On the Initiate step of dispute intake, the "Select dispute reason" error now clears when the user changes the dispute category.
        -   The Visa authorization question now follows the Visa authorization rule more closely. Whether the question is offered now depends on the network transaction ID length and the transaction type.
        -   Accessibility on the card dispute pages is improved:
            -   The heading order on the card dispute pages is corrected.
            -   Screen readers no longer announce cards as buttons.
            -   The small "Ineligible" icon and "Fill details" link are enlarged so they are easier to click.
        -   Errors during store certification testing and installation, which came from clean-up steps that referenced document tables missing on some instances, are fixed
-   **Version 15.4.1 - November 2026**
    -   New:
        -   Card dispute intake now offers three more Mastercard fraud type options, so agents can pick the fraud type that matches the case.
        -   A Colombia-specific claim question about payment reversion has been added for Mastercard fraud disputes, so the case captures the information Colombian regulations require.
    -   Fixed: The review intake step no longer runs more than once for the same dispute, and transactions already sent to the payment network are no longer resubmitted.
-   **Version 14.4.1 - November 2026 \(Australia\)**
    -   New:
        -   Mastercard dispute intake now offers three more fraud type options: Testing by issuer, Undetermined, and First-party misuse. Agents can pick the fraud type that matches the case.
        -   A required Yes/No question now appears on Mastercard fraud disputes for Colombian transactions: has a payment reversion claim been filed under Colombian law? The case captures the information Colombian regulations require.
    -   Fixed: The review intake step no longer runs more than once for the same dispute, and transactions already sent to the payment network are no longer resubmitted.
-   **Version 14.3.0 - October 2026 \(Australia\)**
    -   New: Added functions to count fraud chargebacks for a sold product by chargeback code and before the authorization date, enabling more granular fraud chargeback reporting.
    -   Changed
        -   Extended the Visa UI policy to also remove Mastercard-specific account status options \(FOC, ACG, CRI, SOR\) from the dropdown, preventing invalid combinations from appearing.
        -   Added "Refund Not Processed" \(credit\_not\_processed\) with MCC filter as an additional condition group in the Transaction Merchant Voucher Future Use indicator UI policy.
-   **Version 15.3.3 - October 2026**
    -   New
        -   New backend functions are available to query the count of fraud chargebacks by financial account and card dispute transaction, enabling more precise fraud analysis workflows.
        -   The Refund Not Processed \(credit not processed\) dispute reason now triggers the merchant voucher/future-use question for travel-related merchants on Mastercard transactions, matching the existing goods/services-not-provided behavior.
    -   Changed: The AI Summary component on the dispute record page has been replaced with the ServiceNow Otto context menu, providing a consistent AI-assisted summarization experience. The component is hidden on unsaved records and only appears when the Dispute Summarization skill configuration is active.
    -   Fixed
        -   Retrieving transaction inquiry results for disputes with multiple transactions no longer times out or leaves the UI spinner stuck; the inquiry now runs in a background transaction for both the initial attempt and manual re-triggers.
        -   The sn\_bom.admin role has been granted the permissions needed to execute flows in the credit card disputes scope, resolving an access gap for administrators.
        -   Four Mastercard-specific account status values \(FOC, ACG, CRI, SOR\) are now correctly hidden on Visa dispute forms, preventing them from appearing as invalid options.
        -   Deletion records for 74 platform artifacts are now correctly applied on both fresh installs and upgrades, resolving a gap where they were being skipped due to update-set gating logic.
        -   Orphaned demo data records referencing the BOM Document scope are now removed, fixing Store certification failures on instances where that scope is not installed.
-   **Version 15.2.1 - September 2026**
    -   New:
        -   A merchant price difference indicator field was added to consumer dispute forms, allowing agents to capture and track price discrepancies reported by merchants during the dispute process.
        -   Filtering logic was added to identify undisputed financial transactions for a given set of transactions, enabling more accurate fraud detection in the CE3 fraud filter.
    -   Fixed:
        -   The Visa and Mastercard network UI policies on the authorization screen no longer interfere with each other. Previously, selecting one network would incorrectly hide fields and reset values intended for the other network; each policy now applies only to its own network.
        -   A race condition in the Review Intake screen was eliminated. The "Continue" button previously had a 2–3 second delay before hiding the "Modify Transactions" and "Dispute Reason" buttons, leaving a window where users could modify data and cause inconsistencies. Buttons are now hidden instantly on click, and validation errors are surfaced in dismissible alerts that re-enable the buttons for correction.
        -   The waiver/insurance status UI policy condition was corrected to use the goods\_services\_not\_provided dispute reason, ensuring the field shows and hides under the right circumstances.
    -   Changed: Updated internal application components to support ongoing platform enhancements
-   **Version 14.2.0 - September 2026**
    -   New:
        -   A merchant price difference indicator field was added to consumer dispute forms, allowing agents to capture and track price discrepancies reported by merchants during the dispute process.
        -   Filtering logic was added to identify undisputed financial transactions for a given set of transactions, enabling more accurate fraud detection in the CE3 fraud filter.
    -   Fixed:
        -   The Visa and Mastercard network UI policies on the authorization screen no longer interfere with each other. Previously, selecting one network would incorrectly hide fields and reset values intended for the other network; each policy now applies only to its own network.
        -   A race condition in the Review Intake screen was eliminated. The "Continue" button previously had a 2–3 second delay before hiding the "Modify Transactions" and "Dispute Reason" buttons, leaving a window where users could modify data and cause inconsistencies. Buttons are now hidden instantly on click, and validation errors are surfaced in dismissible alerts that re-enable the buttons for correction.
        -   The waiver/insurance status UI policy condition was corrected to use the goods\_services\_not\_provided dispute reason, ensuring the field shows and hides under the right circumstances.
-   **Version 14.1.2 - August 2026**
    -   Fixed: Disputes with amounts that exactly match the transaction or receipt difference are no longer incorrectly flagged as invalid due to floating-point rounding errors in the dispute amount validation logic.
    -   Changed: Updated the Otto Mark indicator behavior on the ACH and Friendly Fraud common component.
-   **Version 12.0.9 - August 2026 \(Zurich\)**

    Changed: Updated the Otto Mark indicator behavior on the ACH and Friendly Fraud common component.

-   **Version 14.0.0 - July 2026**
    -   New: Added new questionnaire fields, with updated labels, for Mastercard disputes.
    -   Changed: The Visa dispute experience has moved from the Playbook into the dispute Workspace, with a restructured task form and layout for a more streamlined agent experience.
-   **Version 12.0.7 - July 2026 \(Zurich\)**

    New: Added new questionnaire fields, with updated labels, for Mastercard disputes

-   **Version 12.0.5 - June 2026 \(Zurich\)**
    -   Changed:
        -   Updated the label for the dispute reason option from "Failed travel merchant-intra-eea and domestic european transactions only" to "Failed travel merchant specific european transactions only" in the Dispute Intake form to improve clarity for users selecting dispute types.
        -   Enhanced the Dispute Intake Questionnaire form by reorganizing UI sections and updating field visibility rules to streamline the dispute intake process.
        -   Modified client scripts for Credit Voucher Transaction Receipt handling to improve form behavior and validation.
        -   Updated UI policies controlling when fields are shown or hidden on the Dispute Intake form to ensure appropriate fields are displayed based on user selections.
-   **Version 13.2.0 - June 2026**

    Changed: Updated Dispute Intake Questionnaire

-   **Version 13.1.0 - May 2026**
    -   Changed:
        -   Updated internal policy rules to evaluate dispute amount directly from the card dispute transaction instead of from the financial transaction, improving accuracy in policy decisions
        -   Added new questions for Visa-specific dispute scenarios to capture additional information during dispute intake.
    -   Fixed: Resolved intermittent issue where card dispute fields were not properly disabling when users clicked Continue button in the Verifi integration workflow
-   **Version 12.0.4 - May 2026 \(Zurich\)**

    New: Added new questions for Visa-specific dispute scenarios in the to capture additional information during dispute intake

-   **Version 13.0.2 - April 2026**
    -   New:
        -   Added new decision questions, scripts, and macro components to support advanced workflows.
        -   Added new UI policies, questions and scripts to align with the latest. visa rev\(26.1\) changes.
        -   Added new activity type templates and mappings to support customer history tracking and management.
    -   Updated:
        -   Updated few UI policies to align with the latest visa revision\(26.1\) changes
        -   Moved AI engagement event logic to the fso ai scope for better maintainability and separation of concerns.
        -   FSO now uses the native CSM Case Type Selector with Agent and User Criteria support, replacing custom extension logic and legacy components to reduce maintenance overhead and standardize case type handling across all user types.
        -   Enhanced Verifi integration, including updates to UI policies and supporting files for dispute management.
    -   Fixed:
        -   Resolved issues with the getMessage function to ensure accurate messaging in the app.
        -   Fixed minor issues in the MC for smoother user experience.
-   **Version 12.0.3 - April 2026**
    -   Changed
        -   Enhanced user interface policies to dynamically show and hide relevant fields based on dispute type and context.
        -   Updated fraud section user interface policies to improve form usability and data collection accuracy.
        -   Added translations for multiple languages to support global users.
-   **Version 12.2.0 - March 2026**
    -   New:
        -   Added relationship script to get the sn\_bom\_transaction for specific consumer and all financial account this consumer holds.
        -   Added ACL roles for payment card databroker execute ACLs.
        -   Added business rule "Sync case acknowledgment by transactions" to automatically sync case acknowledgment status when all dispute transactions are acknowledged.
        -   Added action to zip uploaded documents using Integration Hub zip plugin
        -   Added external document IDs field in if folder for Card Data Security. Will be used to store merchant document IDs.
        -   Added reusable subflow to attach documents to either skyflow or sys\_attachment
        -   Added client- and server-side validation to prevent future dates for Dispute Reported Date.
        -   Added missing Mastercard reason code mappings to the "Derive Intake Answers from Chargeback Reason Code and Messages" decision table for automatic intake form pre-population for RC 4808, RC 4834
    -   Changed:
        -   Updated the existing recommendation loader and recommendation component, enhanced the UI actions within the recommendation component
        -   Updated default Dispute reported date to the dispute transaction created date \(Card dispute transaction table\)
        -   Updated the read-only option to 'Strict Read Only' for read-only fields
        -   Replaced direct references to the admin role with feature-specific granular admin roles to align with least-privilege access principles.
-   **Version 12.0.1 - February 2026**

    Changed: Fixed the accessibility issue on transaction components in the BLSP portal.

-   **Version 12.0.0 - December 2025**
    -   New:
        -   Initiation Process:
            -   Common:
                -   Introduced unified intake process for card and non-card \(ACH\) transactions
                -   Enhanced views in Initiation/Review flow to also support ACH transactions in workspace, portal, and VA
                -   Added new playbook and decision tables to determine dispute category and reason codes
                -   Duplicate check logic and messaging when financial transactions have existing dispute cases
                -   Case triaging framework for automating dispute case prioritization
            -   Non-cards:
                -   ACH Email Communication: Pre-defined email templates with e-signature support for customer communication via Written Statement of Unauthorized Debit \(WSUD\) forms
                -   Document Management: Added support for WSUD document definitions with attachment components
                -   New activity for collecting and signing documents in Initiate and Review
                -   Added questionnaires for ACH dispute handling
        -   Processing:
            -   Non-cards:
                -   Introduced end-to-end dispute processing from investigation to closure for ACH transactions
                -   Defined service level agreements \(SLAs\) for ACH dispute processes
                -   New workspace for handling ACH transactions dispute lifecycle
                -   New Email Templates for communication tasks email
            -   Cards:
                -   Defined service level agreements \(SLAs\) for Mastercard dispute processes
                -   Changes supporting end-to-end Mastercard integration
                -   Capability to add documents to a dispute task on workspace
    -   Fixed: Fixed the transaction closure flow at investigation stage when the decision taken is to write off the dispute amount
-   **Version 11.1.0 - October 2025**
    -   New
        -   Enhanced Error Handling
            -   Added better error handling when authorization code is not available
            -   Implemented fallback logic for missing authorization codes
    -   Changed
        -   Visa 25.2 VROL Compliance Updates
            -   Updated questionnaire with revised terminology for Visa 25.2 VROL compliance
            -   Changed transaction-related questions to use ""payment credential"" instead of ""card"" terminology
            -   Updated merchant status question to ""Is the merchant insolvent or bankrupt?"" for clarity and compliance
        -   Transaction Handling Improvements
            -   Made fields conditionally mandatory based on transaction type
            -   Enhanced the logic to populate same authorization transactions automatically
            -   Improved reference qualifier functionality for same authorization transactions
        -   Code Quality Enhancements
            -   Enhanced code readability with better variable naming and formatting
            -   Optimized query performance for transaction lookups
    -   Fixed
        -   Reference Qualifier Issues
            -   Fixed reference qualifier query by properly using authorization code variable
            -   Fixed potential null reference issues in dispute transaction handling
-   **Version 10.2.2 - October 2025**
    -   New:
        -   Enhanced Error Handling
        -   Added fallback logic for missing authorization codes
        -   Implemented proper error handling when authorization code is not available
    -   Changed:
        -   Visa Questionnaire Updates
            -   Updated questionnaire with revised terminology for Visa compliance
            -   Changed transaction-related questions to use "payment credential" instead of "card" terminology
            -   Updated merchant status question to ""Is the merchant insolvent or bankrupt?"" for clarity
            -   Transaction Handling Improvements
                -   Made fields conditionally mandatory based on transaction type
                -   Enhanced the logic to populate same authorization transactions automatically
                -   Improved reference qualifier functionality for authorization transactions
                -   Updated variable names for better code readability
            -   Code Quality Enhancements
                -   Enhanced code formatting and structure
                -   Optimized query performance for transaction lookups
    -   Fixed:
        -   Reference Qualifier Issues
            -   Fixed reference qualifier query by properly using authorization code variable
            -   Fixed potential null reference issues in dispute transaction handling
            -   Added proper fallback query \('sys\_id=-1'\) when authorization code is missing
-   **Version 11.0.0 - August 2025**
    -   New:
        -   Added a new page "Dispute Workspace" for Dispute transaction records
        -   Added E2E flow for managing disputes lifecycle under Mastercard's network
    -   Changed:
        -   Updated trigger condition for common Dispute Transaction playbook to not run for Mastercard transactions
        -   Added support for B2B2C/B2B2E usecase.
        -   Moved next activity status determination logic for Dispute case to decision table
-   **Version 10.2.0 - May 2025**

    New: Added a step to the card dispute application to identify and take action for friendly fraud cases.

-   **Version 10.1.0 - April 2025**
    -   Added a new client script to a field in the Dispute Intake table.
    -   Removed data column 'is\_parcelado' from Dispute Intake table.
    -   Modified some UI policies, forms, and sections.
    -   Updated an error message in the client script.
-   **Version 10.0.0 - March 2025**
    -   New:
        -   Added new data fields to Dispute Intake, Card Disputes Task, and Card disputes transaction tables to capture more information
        -   Added fix script to enable audit for Card Disputes Transaction
        -   Introduced dedicated playbooks for Card Dispute Transaction - one for Visa and other card networks
        -   Integrated Visa API touchpoints into the Case and Transaction playbooks for Visa disputes \(requires Visa integration installation\)
        -   Added "Select associated transactions" activity in playbook to select associations when Visa integration is enabled
        -   Included a "Fill additional transaction questions" activity for handling disputes involving multiple transactions
        -   Added activities to manage pre-arbitration and arbitration process for Visa disputes
    -   Changed:
        -   The Card Disputes Service Case playbook now includes a processing lane, and Investigation and Chargeback actions have been shifted to the Transaction level playbook to facilitate independent movement and processing of each transaction
        -   A new report has been added to the dispute agent's landing page to highlight instances where acquirers have missed the response deadline
-   **Version 9.1.0 - February 2025**
    -   New:
        -   Added a new custom activity to resume dispute cases initiated by VA.
        -   Provided financial account write access to consumers and customers, allowing them to select a financial account after case creation, for example, in the 'Resume dispute case' activity.
        -   Created access for card disputes transactions for agents, agent connectors, and contributors.
        -   Added a form view to collect financial account and financial transaction details for VA, and implemented UI policies.
        -   Added business rules to copy VA financial transactions and additional transactions \(only in the fraud category\) to the existing financial transactions field.
    -   Changed:
        -   Updated the case playbook to handle VA-initiated cases by moving intake creation and reason code update logic to the flow.
        -   Updated the scope name in the reference qualifier for the Financial transactions field.
        -   Updated translation changes for Q1.
-   **Version 8.0.1 - November 2024**
    -   New:
        -   Added generic intake table for cardholder and agent.
        -   Added UI policies, business rules, views, client scripts for new intake tables.
        -   Added Reason code message field to Card disputes transaction.
    -   Changed:
        -   Updated references of card provider to use transaction Network ID to support multi-network.
        -   Updated the reason code calculation logic to be at each transaction level, instead of case level.
        -   Updated disclaimer message on Submit activity.
        -   Updated view on completion of record generator activity.
        -   Setting display property false for Associated transaction field and added fix script for that.
        -   CardDisputesTaskAjax has been made as Sandbox enabled as false.
    -   Removed: Removed Account status as of transaction date, Dispute amount modification reason, Reason code, Reason code message and Suggested reason code from Card disputes transaction table.
-   **Version 7.0.5 - October 2024**

    Removed Late Presentment from processing Error decision question.

-   **Version 7.0.3 - September 2024**

    Fixed: Updated record generator activity to show only form view on activity completion, without any clickable cards.

-   **Version 7.0.1 - August 2024**

    New

    -   New:
        -   Added configurations to integrate the dispute flow with Mastercard questionnaire and chargeback eligibility rules
        -   Added summarization feature for dispute case
        -   Added technical dashboard landing pages for dispute manager, card agent and dispute agent
        -   Introduced a user-friendly portal interface that enables customers to easily start and manage disputes.
        -   Added new fields for deriving category:
        -   What issue are you experiencing with the transaction?
        -   Did you authorize the transaction?
        -   What is the issue that you are experiencing?
        -   Do you recognize the merchant and the purchase?
    -   Changed:
        -   Existing landing page view changed to a new dashboard view
        -   Modified playbook flow to support both cardholder and agent flow
    -   Fixed: Fixed security defect with adding of report\_view ACL for tables sn\_bom\_credit\_card\_disputes\_transaction
    -   Removed:
        -   Removed existing landing pages and respective accessibility records
        -   Deactivated subflow, action and activity definition for creating questionnaire
-   **Version 5.0.0 - May 2024**
    -   New:
        -   Migrated data from FSO service category \(sn\_bom\_service\_definition\_category\) table to CSM service category\(sn\_csm\_case\_types\_service\_category\) and relationship tables
        -   Added Event Inquiry app as a dependency
        -   Added the following field to Card Disputes Service Case
            -   TI event ID
        -   Added a decision table to configure Visa dispute questionnaire
        -   Added new menus for Next experience dashboard menu
    -   Changed:
        -   Modified configuration for localization support
        -   Modified playbook to
            -   Spawn applicable tasks dynamically
            -   Add new lane and fields for closure of case
    -   Removed:
        -   Deprecated sn\_bom\_credit\_card.requestor role and related UI actions
        -   Removed the dependency to Guided Decisions Experience
        -   Removed the following fields from Card Disputes Transaction
            -   1.  Card network
2.  Card type
3.  Merchant address
4.  Merchant city
5.  Merchant country
6.  Merchant name
7.  Merchant state
8.  Merchant phone number
9.  Merchant URL
10. Merchant email
11. Merchant postal code
12. Merchant country code
13. Merchant category code \(MCC\)
14. Central processing date
15. Jurisdiction
16. Product description
17. Transaction amount
18. Transaction date
19. POS condition code
20. Entry mode
21. Fraud report ID
22. Chargeback rights indicator
23. Reimbursement attribute
24. Business application ID
25. CAVV type
26. Processing code
        -   Removed the following field from Card Disputes Service Case: Are supporting documents available?
-   **Version 4.0.0 - February 2024**
    -   New:
        -   Added the Guided Decision Experience app as a dependency
        -   Added configuration for questionnaire and chargeback eligibility rules for VISA
        -   Added the below fields to the Card Disputes Service Case table:
            -   Category
            -   Reason code
            -   Cardholder permission
            -   Account status as of transaction date
            -   Are supporting documents available?
        -   Added the below fields to the Card Disputes Transaction table:
            -   Reason code
            -   Chargeback eligibility
            -   Chargeback eligibility reason
            -   Processing code
            -   CAVV Type
            -   Business Application ID
            -   POS condition code
            -   Entry mode
            -   Exception type
            -   ROL transaction ID
            -   Visa case number
            -   Visa dispute ID
            -   Fraud report ID
            -   Merchant address
            -   Merchant phone number
            -   Merchant URL
            -   Merchant email
            -   Merchant postal code
            -   Merchant country code
            -   Merchant category code
        -   Horizontal process layout for disputes. Added 'Case information' and 'State of transaction' widgets for the disputes record page.
    -   Changed:
        -   All list activities to open form on same playbook activity
        -   Migrated the agent assist pages to UIB layout 3.0
    -   Removed:
        -   Removed Dispute Reason and Fraud alert fields in the Card Dispute Service Case table
        -   Removed Dispute Reason field in the Card Dispute Transaction table
        -   Removed field Do you suspect fraud? from the Card Dispute Task table
-   **Version 2.5.0 - November 2023**
    -   New:
        -   Added email notifications for card dispute cases &amp; transactions.
        -   Added list edit ACL on dispute transaction table for users with roles sn\_bom\_credit\_card.dispute\_agent\_connector, sn\_bom\_credit\_card.contributor, sn\_bom\_credit\_card.dispute\_agent.
    -   Changed:
        -   Updated label for the 'Did merchant respond?' field to 'Merchant response' and updated the choice values.
        -   Moved product model demo data from the 'sn\_bom\_card\_model' table to 'sn\_ent\_card\_service\_model' table.
        -   Updated dispute card transactions playbook name to Card Disputes.
        -   Updated 'Submission comment' field label to 'Comment' in 'sn\_bom\_credit\_card\_disputes\_service' table
        -   Updated 'Chargeback details' field label to 'Chargeback reason code and description' in 'sn\_bom\_credit\_card\_disputes\_task' table
        -   Updated 'Transaction verified' field label to 'Customer response' in 'sn\_bom\_credit\_card\_disputes\_transaction' table
-   **Version 2.4.0 - August 2023**
    -   New
        -   Added approval process for card dispute playbook flow
        -   Added landing page for card dispute manager
        -   Added email template for card dispute flow
-   **Version 2.3.0 - May 2023**
    -   New:
        -   Added UX page properties for the Agent Assist on Voltron record page.
        -   Added localization changes.
    -   Changed: Updated Dispute Card transactions playbook activity name from Alert merchant to Alert participating merchant.
-   **Version 2.2.0 - February 2023**
    -   Changed:
        -   Updated contributor roles
        -   Updated UI actions for case
-   **Version 2.1.0 - November 2022**
    -   New: Added business location functionality
    -   Fixed: Fixed dark theme issues
-   **Version 2.0.0 - August 2022**
    -   New:
        -   Added configuration for document signing with integration to Document Template
        -   Added Document processor features
    -   Changed: Updated existing flows to support new document functionalities
    -   Removed: Financial document services application dependencies
-   **Version 1.0.6 - May 2021**

    Changed: Financial Services Core application dependency version has been updated

-   **Version 1.0.5 - March 2021**
    -   New: Added support of Serivce Definitions
    -   Changed: Moved plugin dependencies to Financial Services Operations Core
-   **Version 1.0.4 - September 2020**

    Provides capabilities to consolidate requests for a Card Operations team and route them through workflows to the appropriate middle and back office teams.


