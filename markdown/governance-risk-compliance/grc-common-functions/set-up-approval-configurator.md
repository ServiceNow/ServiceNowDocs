---
title: Set up an approval configuration record
description: Set up an approval configuration record to enable multiple levels of approvals and select approvers for each level based on approval rules.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-common-functions/set-up-approval-configurator.html
release: brazil
product: GRC Common Functions
classification: grc-common-functions
topic_type: task
last_updated: "2026-11-27"
reading_time_minutes: 1
breadcrumb: [Approver Configurator for setting up approvals, Common GRC features, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Set up an approval configuration record

Set up an approval configuration record to enable multiple levels of approvals and select approvers for each level based on approval rules.

## Before you begin

The GRC: Approver Configurator \(sn\_grc\_appr\) application for approval configurations is installed with the GRC: Policy and Compliance Management application.

Role required: sn\_grc\_appr.admin, sn\_compliance\_ws.corporate\_compliance\_analyst, sn\_compliance\_ws.corporate\_compliance\_manager

## Procedure

1.  Navigate to **All** &gt; **Assignment and Approval Configurations** &gt; **Approval Configurations**.

2.  Select **New**.

    The Approval Configuration New Record is displayed.

    \[Omitted image "approval-config-new-record.png"\] Alt text: Approval Configuration new record.

3.  On the form, fill in the fields.

    For information on the fields in the form, see [New approval configuration form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/approval-config-new-record.md).

    **Note:** You cannot have more than one approval configuration applying to the table with the same priority.

4.  Select **Submit**.


-   **[New approval configuration form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/approval-config-new-record.md)**  
Use the Approval Configuration New Record form to create an approval configuration record.
-   **[Create assignment configuration form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/assignment-configuration-new-record.md)**  
Use the Assignment Configuration new record form to create auto-assignments for regulatory events of the type regulatory alert.

**Parent Topic:**[Using Approver Configurator for setting up approvals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/approval-configuration.md)

