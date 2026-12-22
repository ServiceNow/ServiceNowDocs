---
title: Risk Management Administration
description: Using the Risk Management application, administrators can customize risk categories, risk criteria, risk management properties, and risk assessment types.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-risk-management-workspace/Administration.html
release: brazil
product: GRC: Risk Management Workspace
classification: grc-risk-management-workspace
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Risk Management detailed setup, Configure, Risk Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Risk Management Administration

Using the Risk Management application, administrators can customize risk categories, risk criteria, risk management properties, and risk assessment types.

## Risk criteria

Risk criteria are the scoring values attributed to the likelihood that a risk occurs, and the impact to your organization if the risk does occur.

Risk criteria thresholds define a high/likely or low/unlikely score as shown:

|Likelihood|Impact|Scores|
|----------|------|------|
|1 = Extremely Unlikely|1 = Very Low|0-5 = Very Low|
|2 = Unlikely|2 = Low|6-10 = Low|
|3 = Neutral|3 = Moderate|11-15 = Moderate|
|4 = Likely|4 = High|16-20 = High|
|5 = Extremely Likely|5 = Very High|21-25 = Very High|

Each Likelihood, Impact and Score band has a maximum value. For a Likelihood band, it is a percentage \(for example, 60%\). For an Impact or Score band, it is a currency amount. The maximum value is the upper limit of the band: a value at or below it falls in that band. The system calculates a risk score by multiplying the impact amount by the likelihood percentage, and then finds the Score band that contains the result.

|Name|Description|
|----|-----------|
|A list of tables that are available in the **Applies to** field on forms|If this field is blank, all tables are available on the various forms for Entity Types, Entities, and Risks. Defines a comma-separated list of tables that are available in the **Applies to** field on the Entity Type, Entity, and Risk form. Add **.extended** after the table name to include all extended tables.|

## Assessment types

Risk managers can create a new set of questions for each risk assessment. See [Create an assessment type](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/create-assessment-type.md).

**Parent Topic:**[Risk Management detailed setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/setup-risk-management.md)

