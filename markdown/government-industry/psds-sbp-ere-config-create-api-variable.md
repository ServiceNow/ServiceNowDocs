---
title: Create a case API Variable with the Policy as Code Engine \(PaCE\) Social Benefits Playbook Eligibility Rules Engine​
description: Create a case API variable to transfer the information collected from the case to the PaCE eligibility rules engine.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-sbp-ere-config-create-api-variable.html
release: brazil
topic_type: task
last_updated: "2025-12-02"
reading_time_minutes: 1
breadcrumb: [Configure Eligibility Rules Engine Policies, Configure Eligibility Rules Engine, Social Benefits Playbook, Playbooks and Solutions, Configure agent workspaces, Configure, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a case API Variable with the Policy as Code Engine \(PaCE\) Social Benefits Playbook Eligibility Rules Engine​

Create a case API variable to transfer the information collected from the case to the PaCE eligibility rules engine.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **Workspaces** &gt; **CRM Workspace**.

2.  From the CRM Workspace sidebar, navigate to the **Policy Home**.

3.  Select the **API Variables** list.

4.  Select **Add** to create an API variable.

5.  On the form, fill in the fields.

    |Field|Value|
    |-----|-----|
    |Label|Case Reference|
    |Name|case\_reference|
    |Type|Reference|
    |Description|Case Reference|
    |Table|Social Benefit Case|
    |Match Criteria|Select first match|

6.  Select **Save**.

    The alert dialog **API Variable Case Reference inserted** confirms the API variable was created and inserted.


