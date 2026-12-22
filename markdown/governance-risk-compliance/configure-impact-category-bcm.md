---
title: Configure an impact category for Business Continuity Management
description: Configure an impact category to define the timeframe during which the organization would experience a downtime of its business processes. Based on the timeframe, you can determine the recovery time objective \(RTO\) of the assets that the business process depends on.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/configure-impact-category-bcm.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [BCM in the Classic Workspace, Configure, Business Continuity Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Configure an impact category for Business Continuity Management

Configure an impact category to define the timeframe during which the organization would experience a downtime of its business processes. Based on the timeframe, you can determine the recovery time objective \(RTO\) of the assets that the business process depends on.

## Before you begin

Role required: sn\_bcm.admin

## About this task

Recovery time objective \(RTO\) measurement helps to verify the key points:

-   Assets are recovered in time to support any parent dependencies.
-   Identify gaps in asset recovery capabilities.
-   Prioritize asset recovery if there is a loss scenario.

RTO calculates the acceptable time to restore the business function. Recovery Point Objective \(RPO\) confirms that maximum tolerable data loss is not exceeded.

## Procedure

1.  Navigate to **Business Continuity** &gt; **General Administration** &gt; **Impact Categories**.

2.  Click **New**.

3.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Name of the impact category.|
    |Contributes to|Contribution to RPO or RTO as a result of the impact on business disruption. If the impact category contributes to Recovery Point Objective, then the Impact analysis questions related list appears.|
    |Applicable timeframes|Duration of business process disruption. This field appears only if the **Contributes to** field value is RTO.|
    |Maximum RTO value|Metric that calculates the maximum time limit within which the business must recover an element after a disruption.|
    |Description|Brief description of the impact category.|

4.  Click **Submit**.

5.  If your impact category contributes to the recovery point objective, click the record that you created in the Impact Categories list.

    1.  Click **New** in the Impact analysis questions related list.

    2.  Enter an impact question on the impact category in the **Question** field.

        The Impact category field auto-populates the category of business impact.

    3.  Enter a short description about the impact analysis question in the **Description** field.

    4.  Click **Submit**.


