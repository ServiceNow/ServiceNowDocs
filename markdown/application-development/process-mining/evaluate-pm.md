---
title: Evaluation projects
description: Process Mining offers four evaluation projects to help you understand the product functionality with your own data. The Process Mining plugin \(sn\_po\) is activated by default in all your production instances enabling you to use the evaluation projects.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/process-mining/evaluate-pm.html
release: brazil
product: Process Mining
classification: process-mining
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Explore, Process Mining, Discover, AI Workflow Factory Prime, Agentic app development, Building applications]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Evaluation projects

Process Mining offers four evaluation projects to help you understand the product functionality with your own data. The Process Mining plugin \(sn\_po\) is activated by default in all your production instances enabling you to use the evaluation projects.

## Evaluation project type

To evaluate Process Mining, you use evaluation projects, a separate project type. You don't need a license to use them, and using one doesn't count against any entitlement or quota.

## How evaluation projects are mined

-   Incident Management and CSM evaluation projects are pre-mined automatically once a month on production instances. The results are ready to explore as soon as you open them. You don't need to wait for a mining run to finish.
-   HR and Security Incident evaluation projects mine on demand, scoped to your own data access, because these tables often contain sensitive information.

## Finding evaluation projects

If you're in the Process Mining Workspace and don't yet have any full projects set up, you're guided directly to the available evaluation projects instead of landing on an empty screen. You can also discover and open evaluation projects directly from the Platform Analytics workspace, and from a KPI details page, without switching workspaces first.

## Customizing evaluation projects

The project owner, Process Mining power users, admins, and users who have shared write access to the project can customize evaluation projects within guardrails that keep them consistent:

-   The 7-day, 3,600-record scope always applies, regardless of customization. The filter conditions that you add apply in addition to that scope.
-   You can add filter conditions to exclude unwanted information \(such as auto-closed or test records\) from an evaluation project's scope.
-   You can use any field as an activity or a breakdown.
-   Advanced conditions aren't available for evaluation projects.

## Changing evaluation project ownership

Each project has an owner, which is the user who created it. If the owner is no longer present in the system, an administrator can change the owner so that the project can be mined.

-   The option to change the project owner is visible only to users who have the Process Mining admin role \(sn\_process\_mining\_admin\). It appears in two places:
    -   With the **Run evaluation** button \(Only available when the user is not present in the system\).
    -   In the project’s three-dot menu, which is always available for both evaluation projects and standard projects.
-   When you change the owner of a project that was already mined, the system cancels all previous versions of the project.
-   The system adds the new owner to the project's watch list, so the new owner receives notifications when the project is mined.
-   Changes to the project owner are audited.

## Turning evaluation projects off

To opt out of evaluation projects entirely, use an instance-level setting.

The `promin.feature.enable_evaluation` system property helps you turn on or turn off the evaluation projects. For a list of Process Mining system properties, see [Process Mining properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/components-installed.md).

-   **[Process Mining evaluation project for Incident Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/evaluation-pm-inci-manag.md)**  
Process Mining evaluation project for Incident Management enables you to familiarize with improving your process with Process Mining capability.
-   **[Process Mining evaluation project for Customer Service Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/evaluation-pm-csm.md)**  
Process Mining evaluation project for Customer Service Management \(CSM\) enables you to familiarize with improving your process with Process Mining capability.
-   **[Process Mining evaluation project for Human Resources](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/evaluation-pm-hr.md)**  
Process Mining evaluation project for Human Resources \(HR\) enables you to familiarize with improving your process with Process Mining capability.
-   **[Process Mining evaluation project for Security Incident](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/evaluation-security.md)**  
Process Mining evaluation project for Security Incident enables you to familiarize with improving your process with Process Mining capability.
-   **[Run the Process Mining evaluation project](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/run-evaluation-project.md)**  
Run the Process Mining evaluation project to familiarize with improving your process with Process Mining capability.

**Parent Topic:**[Exploring Process Mining](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/explore-process-mining.md)

**Related topics**  


[Process Mining architecture]()

[Key features of Process Mining]()

[Process Mining workspace]()

