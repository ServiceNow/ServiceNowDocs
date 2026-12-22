---
title: Exploring Dispute Rules Content Pack for Nacha
description: Learn how the Dispute Rules Content Pack for Nacha application helps ensure that your organization can properly categorize and process automated clearing house \(ACH\) disputes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/exploring-dispute-rules-content-pack-for-nacha.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 3
keywords: [explore]
breadcrumb: [ACH dispute processing, Dispute Management, Explore, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Exploring Dispute Rules Content Pack for Nacha

Learn how the Dispute Rules Content Pack for Nacha application helps ensure that your organization can properly categorize and process automated clearing house \(ACH\) disputes.

## Dispute Rules Content Pack for Nacha overview

Nacha, originally known as the National Automated Clearinghouse Association, is the steward of the ACH network in the United States. It governs the rules and standards for electronic ACH payments, including how disputes and return transactions must be handled by financial institutions.

The Dispute Rules Content Pack for Nacha application enables your agents to access Nacha operating guidelines to check the eligibility of disputed ACH transactions. It provides a central reference for ACH return reason codes and the logic used to determine them based on the operating guidelines.

Dispute Rules Content Pack for Nacha includes 10 reason codes and the predefined logic to determine if the codes apply to a disputed transaction. See [Dispute Reason Codes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/components-installed-with-dispute-rules-content-pack-for-nacha.md) for more information.

## Dispute Rules Content Pack for Nacha users

|User|Description|
|----|-----------|
|Dispute Agents, Customers|After filling out the dispute questionnaire, a dispute agent or customer can capture the correct dispute category and reason code for an ACH transaction dispute, in accordance with Nacha guidelines for filing a chargeback.|

The content pack doesn’t add any roles. Access is controlled by the roles of the parent Financial Services Card Operations application. For more information, see [Exploring Dispute Rules Content Pack for Nacha](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-dispute-rules-content-pack-for-nacha.md).

## Dispute Rules Content Pack for Nacha workflow

The following infographic shows the workflow for submitting an ACH dispute with Dispute Rules Content Pack for Nacha.

\[Omitted image "dispute-intake-flow-nacha.png"\] Alt text: A flow diagram showing an ACH dispute workflow. For details, refer to the following description.

1.  The agent initiates a dispute case in Financial Services Workspace, or the customer initiates a case in the service portal.
2.  The user selects the financial account and disputed transaction\(s\).
3.  After the user completes the dispute questionnaire, the decision tables, rules, and flows/actions in Dispute Rules Content Pack for Nacha help to determine the dispute category and dispute reason based on the Nacha guidelines.
4.  The user uploads supporting documentation as required.
5.  The user finally agrees to the submission disclaimer and submits the dispute.

## Dispute Rules Content Pack for Nacha benefits

Key benefits of using the Dispute Rules Content Pack for Nacha include:

-   Disputes are effectively managed and resolved by the agents.
-   Dispute cases are thoroughly reviewed and analyzed for optimal outcomes.
-   Nacha operating guidelines are accurately applied by the agents.
-   Collaborative efforts with customers ensure that the required documentation is completed, including Written Statement of Unauthorized Debit \(WSUD\).
-   Disputes are categorized for accurate processing.
-   Chargeback eligibility is determined based on the ACH chargeback eligibility rules.

## What to explore next

To learn more about configuring and using Dispute Rules Content Pack for Nacha, see:

-   [Install the Dispute Rules Content Pack for Nacha](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-rules-content-pack-nacha-install.md)
-   [ACH case processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/ach-case-processing.md)
-   [ACH transaction processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/work-dispute-ach.md)
-   [Dispute Rules Content Pack for Nacha reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-rules-content-pack-nacha-reference.md)

