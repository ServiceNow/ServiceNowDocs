---
title: Connecting EAP with Collaborative Work Management
description: Enhance visibility and streamline planning for your Agile teams by connecting Enterprise Agile Planning \(EAP\) with Collaborative Work Management \(CWM\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-business-management/collaborative-work-management/cwm-integration-with-eap.html
release: australia
product: Collaborative Work Management
classification: collaborative-work-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Use, Collaborative Work Management \(CWM\), Strategic Portfolio Management]
---

# Connecting EAP with Collaborative Work Management

Enhance visibility and streamline planning for your Agile teams by connecting Enterprise Agile Planning \(EAP\) with Collaborative Work Management \(CWM\).

## Overview of EAP-CWM connection

The EAP-CWM integration enables organizations to connect strategic program planning with team-level execution in a single system, eliminating silos and improving delivery predictability.

Using EAP, program managers and release train engineers can define Program Increment \(PI\) objectives, align Epics, Features, and Stories, create sprints for teams, and manage cross-team dependencies. After completing a PI, they can conduct PI retrospectives and update roadmaps for the next cycle. These capabilities ensure that enterprise priorities are clearly structured and traceable across all levels.

By linking EAP to CWM, product owners and team members can plan and execute sprints, manage agile stories alongside operational tasks such as incidents. They can also track progress and hold team-level retrospectives, all within the same workspace.

This connection between the applications reduces context switching and ensures that both planned and unplanned work is accounted for, without losing alignment to strategic goals. The result is end-to-end transparency where leadership can track progress against PI goals through EAP, while teams maintain flexibility to adapt to changing priorities.

## Workflow of EAP-CWM integration

1.  EAP admin connects an EAP team to CWM. See [Connect an EAP team with CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/enterprise-agile-planning/connect-an-eap-team-with-cwm.md).
2.  A new Space and Board are created for this EAP team in the CWM workspace.
3.  Existing work items assigned to this EAP team are brought over to the newly created CWM Board through Connected Work filters.
4.  Sprint planning view is enabled for this CWM Board where the existing work items and sprints are automatically shown.
5.  Check team's access to CWM and provide the CWM user \[sn\_cwm.cwm\_user\] to all team members.
6.  EAP team can start creating more work, manage current work, and update progress directly from the CWM Board. See [Sprint planning in CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/agile-sprint-planning-in-cwm.md).
7.  The team's progress and work status is reflected back on the Team dashboard in the EAP workspace. See [EAP Agile Team dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/enterprise-agile-planning/eap-agile-team-dashboard.md)

## Creating or managing sprints for EAP teams in CWM

For EAP teams integrated with CWM, existing sprints and their scheduled work automatically sync to CWM. These details are displayed in the Sprint Planning view on the CWM Board.

Sprint name, state, capacity, and dates all sync automatically from EAP to CWM, including for Agile teams that use non-calendar-based iterations.

When a sprint starts or is completed in CWM, its committed story points sync to the team's iteration in EAP. Committed story points don't include the story points of scrum tasks. Sprints that started before an upgrade can still show higher committed story points in EAP. This occurs because the value was recorded with scrum task story points when the sprint started.

As the team progresses through assigned work, they can update the work status directly in the Sprints section. The sprint can be marked **Complete** from this view and any incomplete work items can be moved either to the backlog or the next sprint, if it exists.

New sprints for the team must be created in EAP. After creating new sprints in EAP, they will sync to CWM, allowing the team to schedule work into these sprints from CWM.

**Note:** Sprints for EAP teams are not created directly at the Agile team level. Sprints are created automatically when a Planning Interval \(PI\) is defined for the parent Agile Release Train \(ART\) in EAP and sync to CWM automatically.

\[Omitted image "eap-cwm-sprints.png"\] Alt text: Sprint planning view for EAP teams in CWM.

## Sprint access on EAP connected Boards

Sprints on a CWM Board that is connected to an EAP team follow the same Space access levels as sprints on any other Board. Users with the CWM user role \[sn\_cwm.cwm\_user\] and Owner or Editor access to the Space can start and complete sprints. They can also change the story points capacity of a sprint. These changes sync to the team's iteration in EAP. Users with Viewer access can view the sprints but can't change them.

Membership in the EAP team and EAP roles aren't considered. A user who isn't a member of the EAP team can still manage the team's sprints if they have Owner or Editor access to the Space.

**Important:** Before you share a Space that contains an EAP connected Board, decide who should manage the team's sprints. Give Owner or Editor access only to those users, and give Viewer access to everyone else.

You can't create or delete sprints for an EAP connected Board from CWM, and you can't edit the sprint name, duration, start date, or end date. Make these changes in EAP.

## Tabs and sprint actions for connected teams

The Home, Backlog, Hierarchy, Planning board, and Docs tabs remain available in EAP for teams connected to CWM.

The **Start Sprint** and **Complete Sprint** options are hidden in the EAP Backlog for these teams. Start and complete sprints from the Sprint planning view on the CWM Board instead.

On the team page in EAP, select **Go to CWM** to open the team's board. In the Sprint planning view of the CWM Board, a banner message states that sprints for the board are managed in EAP.

**Parent Topic:**[Using Collaborative Work Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/collaborative-work-management/using-collaborative-work-management.md)

