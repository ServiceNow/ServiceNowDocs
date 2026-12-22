---
title: Autopilot and Copilot execution modes
description: Autopilot and Copilot execution modes control how independently the CRM Case Management AI Specialist acts when handling cases. Use this information to choose the right mode for your use cases.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/now-assist-for-csm/autopilot-and-copilot-execution-modes-in-crm-case-management-ai-specialist.html
release: brazil
product: Now Assist for CSM
classification: now-assist-for-csm
topic_type: concept
last_updated: "2026-12-01"
reading_time_minutes: 3
keywords: [CRM Case Management AI Specialist, AI Specialist, agentic AI]
breadcrumb: [Explore, CRM Case Management AI Specialist, ServiceNow Otto for CSM, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Autopilot and Copilot execution modes

Autopilot and Copilot execution modes control how independently the CRM Case Management AI Specialist acts when handling cases. Use this information to choose the right mode for your use cases.

CRM Case Management AI Specialist can handle cases from beginning to end. They can verify the customer, classify intent and sentiment, and predict empty fields on incoming cases, then investigate knowledge sources and related cases for resolutions. If the AI specialist requires clarification, it can send updates to the requester through the case activity feed. If a resolution is found, the AI specialist can propose the solution to the requester. If it can't identify a solution with sufficient confidence, it can reroute the case to a human agent to continue the work.

The execution mode of the AI specialist determines its autonomy when performing tasks on cases. The two execution modes are Autopilot and Copilot. Each instance of an AI specialist has its execution mode set in the **Investigate and resolve task configuration**.

## Autopilot execution mode

In Autopilot mode, the AI specialist performs tasks on cases without pausing to request permission before acting. This is the default configuration.

The general flow of Autopilot execution is as follows:

1.  A case is assigned to the AI specialist through Advanced Work Assignment, an assignment rule, or manual assignment.
2.  The AI specialist triages the case after verifying the customer, contact, and account, and after analyzing the short description, description, attachments, and relevant context.
3.  It searches the knowledge sources in the selected search profile, along with related and historical cases, to identify a solution. It can also ask the requester follow-up questions to get additional information.
4.  If a solution is found, it posts the solution to the requester and marks the case resolved. No requester confirmation is required.
5.  If the requester doesn't respond after the configured number of interactions, the case is rerouted to the fallback assignment group or agent. Set the limit in **Maximum number of interactions before escalation**.

## Copilot execution mode

In Copilot mode, the AI specialist investigates on its own, but it doesn't take action without explicit permission from a human agent.

The general flow of Copilot execution is as follows. The first three steps are the same as in Autopilot mode.

1.  A case is assigned to the AI specialist.
2.  The AI specialist triages the case after verifying the customer, contact, and account, and after analyzing the short description, description, attachments, and relevant context.
3.  It searches the knowledge sources in the selected search profile, along with related and historical cases, to identify a solution. It can also ask the requester follow-up questions to get additional information.
4.  If a solution is found, it presents the proposed solution in the notes and requests confirmation from a human agent.
5.  The human agent reviews the proposed solution.
6.  If the human agent accepts the solution, the AI specialist posts it to the requester and the case moves forward to resolution.
7.  If the human agent doesn't accept the solution, the AI specialist returns to the investigation phase to find an alternate solution.

The same communication and rerouting rules from Autopilot mode apply to Copilot mode.

## Communication with customers

The AI specialist uses the case activity feed to communicate with the requester, using the activity note template mapped to each resolution state in **Response formatting**. When **Post work notes** are enabled, the activity note is also written to the record's work notes field.

The AI specialist doesn't send emails on its own. If you have emails configured to notify customers that their case has changed state or received comments, those emails are still sent. To change that behavior, update the email notification settings. They are unaffected by the execution mode of the AI specialist.

## Configuring execution mode

When you configure or activate an AI Specialist, you choose which execution mode it uses. There is no global setting that affects the execution mode of all AI specialists. You can change the execution mode at any time, and copies of the AI specialist can use different modes from the base specialist.

