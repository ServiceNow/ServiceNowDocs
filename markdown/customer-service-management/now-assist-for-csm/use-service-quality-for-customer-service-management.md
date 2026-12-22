---
title: Use Automated Quality Assurance for CSM
description: Installing the ServiceNow Otto CSM plugin automatically installs the dependent ServiceNow Otto for Service Quality plugin, through which the Automated Quality Assurance skill can be used.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/now-assist-for-csm/use-service-quality-for-customer-service-management.html
release: brazil
product: Now Assist for CSM
classification: now-assist-for-csm
topic_type: concept
last_updated: "2026-12-02"
reading_time_minutes: 3
breadcrumb: [ServiceNow Otto for CSM, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Use Automated Quality Assurance for CSM

Installing the ServiceNow Otto® CSM plugin automatically installs the dependent ServiceNow Otto for Service Quality plugin, through which the Automated Quality Assurance skill can be used.

The Automated quality assurance \(QA\) / Service Quality skill evaluates cases that meet its trigger conditions, such as when a case moves to the **Closed** state. An admin can set trigger conditions based on their preferences. Each evaluated case is scored against a set of parameters. You can change the weights and active status of base system parameters, and you can fully customize custom parameters.

Each evaluated case receives a quality score and feedback. Managers can review scores across their teams in the dashboard, and agents can view the scores for their own closed cases.

## Overview of the Automated Quality Assurance skill

The skill scores cases that meet its trigger conditions against a set of parameters. Admins control which parameters count toward the score and how much each one is weighted. Managers see QA scores and trends at the team and live agent level in the dashboard. Customer service agents see the scores for their own closed cases.

Scores apply to cases that are created newly. Changes to parameters or weights don't recalculate historical scores.

## Use case

A live agent resolves a case and moves it to the **Closed** state. The skill is triggered automatically and scores against the active parameters and generates feedback. The evaluation summary and the case score appear on the QA case summary tab on the case record page. Evaluated cases also appear on the agent and manager dashboard. The agent can see the score on the agent dashboard.

## Primary features

-   Automatic review when a case is closed: The skill triggers when the trigger conditions are met. No manual trigger by an agent or manager is needed.
-   Metrics: You can add your own QA criteria along with the base system criteria. Each parameter definition contains the criteria for how to evaluate a case.
-   Activate, deactivate, and re-weight parameters: Admins can add custom parameters but only within custom categories. Base system categories can't be edited or modified.
-   Manager dashboard: Managers can see QA, category, and parameter scores for each agent, with trend analysis and a list of reviewed cases.

    Managers can also view the case level score for each parameter or category. Managers can see only the cases assigned to agents in their own assignment group only.

    For example, Manager 1 is in assignment group AG1, and Agent 1 is in AG1. Manager 1 can only see cases assigned to Agent 1. Manager 2 is in assignment group AG2, and Agent 2 is in AG2. Manager 2 can only see cases assigned to Agent 2.

-   Agent dashboard: Agents can see their own QA score and case history when the agent role is enabled in the skill's display settings. Agents can view only cases they closed.
-   Manager override: Managers can edit the AI-generated score and individual parameter scores on the case page. Managers have the option to override the score if they don’t agree with it.
-   Not applicable parameters: Managers can mark a parameter as not applicable on the case detail page when the parameter doesn't apply to a case.

## Benefits

The automated quality assurance skill offers the following benefits to teams.

-   Every closed case is scored automatically when trigger conditions are met. With a near 100% coverage of cases, success is measured by the percentage of closed cases that are scored and reviewed.
-   Parameters with clear definitions and scoring criteria reduce subjectivity during scoring.
-   Agents can view their own quality assurance scores and trends on their dedicated agent dashboard.

## Getting started with the automated quality assurance skill

To implement the Auto QA skill, see [Activate the automated quality assurance skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown). Use the guided setup to set up and review your skill configurations before activating the skill.

## Track your progress

After you activate the skill, you can track how your agents are improving with the help of the quality assurance scores. Managers can see the score of all the agents within their assignment group. Similarly, agents can see their own quality assurance score on their agent dashboard. To learn more about manager and agent dashboards, see [Use automated quality assurance dashboard as a live agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/now-assist-for-csm/use-quality-assurance-dashboard-as-an-agent.md) and [Use automated quality assurance dashboard as a manager](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/now-assist-for-csm/use-quality-assurance-dashboard-as-a-manager.md).

