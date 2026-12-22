---
title: Confirm indicator-indicator potential relationships
description: Define the potential relationships between the objects.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/threat-intelligence-security-center/define-indicator-indicator-potential-relationships.html
release: brazil
product: Threat Intelligence Security Center
classification: threat-intelligence-security-center
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [indicator-indicator relationships, potential relationships, confirm relationships]
breadcrumb: [Potential Relationships, TISC Library Repository, Threat Intel Library, Use, Threat Intelligence Security Center, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Confirm indicator-indicator potential relationships

Define the potential relationships between the objects.

## Before you begin

Role required: sn\_sec\_tisc.analyst

## Procedure

1.  Navigate to **Workspaces** &gt; **Threat Intelligence Security Center**.

2.  Click on **Threat Intel Library** icon on the workspace.

3.  Go to **Potential Relationships** &gt; **indicator-indicator**.

4.  Select the observable record.

5.  Click **Confirm Relation**.

    A Potential relationship record is ideally confirmed based on automated correlation rules. Once you confirm the relationship, then the observables record will move to the Relationships section which means that the relation between the observables to observables is confirmed.

    The record shows a confirmed relation only when the correlation rules are matched. For example, a potential relationship is confirmed when two observables of type URLs has the same domain name.

    Alternatively, you can also create new observables record by linking the observables from the list of observables and confirm the relationships from the related records tab of each observable.

    1.  Open any Observable record.

    2.  Go to **Related Records** tab.

    3.  Click the **Link** button.

    4.  Select one or more observable\(s\).

    5.  Click **Link**.

        This will create a new relationship between the selected observable record and the newly linked observables.

6.  Click **Delete** to delete the relationships.


**Parent Topic:**[Potential Relationships](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/threat-intelligence-security-center/potential-relationships.md)

