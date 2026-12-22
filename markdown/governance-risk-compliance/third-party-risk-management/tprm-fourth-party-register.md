---
title: Register a fourth-nth party
description: Register fourth-nth parties after collecting responses from a third party by using the fourth-party registration questionnaire in the Third-party Risk Management application. With the fourth-party registration questionnaire, you can create multiple fourth-nth party records at a time.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/third-party-risk-management/tprm-fourth-party-register.html
release: brazil
product: Third-party Risk Management
classification: third-party-risk-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Monitoring your fourth-nth parties, Monitor third-party risk, Third-party Risk Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Register a fourth-nth party

Register fourth-nth parties after collecting responses from a third party by using the fourth-party registration questionnaire in the Third-party Risk Management application. With the fourth-party registration questionnaire, you can create multiple fourth-nth party records at a time.

## Before you begin

Role required: sn\_vdr\_risk\_asmt.vendor\_risk\_assessor

## Procedure

1.  Navigate to the **Fourth-party templates** tab of a new or active external assessment.

2.  Assign a Fourth-party registration questionnaire to the external assessment by selecting **Add** and then selecting a questionnaire.

    The questionnaire you are using for fourth-party registration can only be sent to third parties.

    You can use the fourth-party registration questionnaire that is included as part of the base system or a custom questionnaire that has the Fourth-party template classification and has a Fourth-party information metric category added.

    The third party must answer the first two questions in each Fourth-party information section. Don’t alter the first eight questions of each section because they’re used for mapping the responses to the new fourth-party record.

    For more information on assessments, see [Assessing your third-party risk](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/third-party-risk-management/tprm-assessing-tpr.md).

3.  When you receive responses from the third-party contact, navigate to the **Downstream Suppliers** tab of the assessment and review the fourth-nth party information that was collected.

4.  Review each fourth-nth party in the list and confirm if that party exists and select **Create new fourth-party** if it doesn’t.

<table id="table_fnc_lyc_y1c"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the fourth-nth party that is associated with the record.

</td></tr><tr><td>

URL

</td><td>

URL for the fourth-nth party.

</td></tr><tr><td>

Downstream supplier

</td><td>

Fourth party record that is used after the fourth-nth party is approved and becomes active. You can enter an existing fourth-nth party by double-clicking \(or using the keyboard shortcut\) the downstream supplier field and selecting the magnifying glass icon \[Omitted image "magnifying-glass-outline-24.svg"\] Alt text:.

 This action helps you view existing records to avoid creating duplicate records.

</td></tr><tr><td>

DUNS number

</td><td>

Unique numeric identifier for the single business entity. A DUNS number isn’t legally required for a business.

</td></tr><tr><td>

Status

</td><td>

Current state in the registration process: **In review**, **Active**, or **Ignored**.

</td></tr></tbody>
</table>5.  Select **Approve** to make each fourth-party record active or select **Ignore** to keep the record inactive.

    Once a fourth-nth party record is active, it’s fully registered and available for use in your risk management program.

    For more information on fourth-nth parties, see [Monitoring your fourth-nth parties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/third-party-risk-management/tprm-monitor-fourth-parties.md).


