---
title: Intent library tables and roles
description: Tables and roles that store and control access to intents, intent sources, and intent tracking results.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/intent-library-tables-roles.html
release: brazil
topic_type: reference
last_updated: "2026-10-22"
reading_time_minutes: 1
keywords: [intent library, tables, roles]
breadcrumb: [Configure email agentic workflows, Use agentic workflows in emails, Notification agent and agentic workflows in Notifications, Notifications, Configure core features, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Intent library tables and roles

Tables and roles that store and control access to intents, intent sources, and intent tracking results.

## Tables

|Table|Description|
|-----|-----------|
|`sn_notif_agents_intent_library`|Stores intents. Includes a status field and Default and Omnichannel views. Domain separated.|
|`sn_notif_agents_intent_tracking`|Stores intent detection and resolution results for interactions. Records are deleted after 180 days. Domain separated.|

## Roles

|Role|Description|
|----|-----------|
|`intent_ai_admin`|Creates and manages intents in the intent library.|

