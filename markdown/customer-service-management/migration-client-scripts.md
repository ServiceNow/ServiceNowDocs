---
title: Client scripts
description: Review all custom client scripts before agents go live in CSM Configurable Workspace. Some scripting approaches from CSM Agent Workspace aren't supported.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/migration-client-scripts.html
release: brazil
topic_type: task
last_updated: "2026-10-25"
reading_time_minutes: 1
breadcrumb: [Migrate Agent Workspace features to CSM/FSM Configurable Workspace, Migrate from Agent Workspace to CSM/FSM Configurable Workspace, CRM Workspace, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Client scripts

Review all custom client scripts before agents go live in CSM Configurable Workspace. Some scripting approaches from CSM Agent Workspace aren't supported.

## Before you begin

Role required: admin

## About this task

-   CSM Configurable Workspace doesn't support DOM manipulation.
-   Jelly scripting works differently. UI macros, UI pages, and formatters that use Jelly scripting don't appear in CSM Configurable Workspace. These can be built in UI Builder through a page collection page.
-   Client scripts need migration.

**Procedure**

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Client Scripts**.

2.  Filter the list by the tables your agents use, such as Case \[sn\_customerservice\_case\].

3.  Open each client script and sort it into one of the following categories.

    |Category|Description|
    |--------|-----------|
    |**Works differently, test it**|The script doesn't manipulate the DOM or use Jelly scripting. Client scripts need migration, so test it in CSM Configurable Workspace.|
    |**Works differently, rebuild it**|The script uses Jelly scripting, such as UI macros, UI pages, or formatters. These don't appear in CSM Configurable Workspace. These can be built in UI Builder through a page collection page.|
    |**Not supported**|The script uses DOM manipulation, which isn't supported.|

4.  Test the scripts in the Works differently, test it category in CSM Configurable Workspace before go-live.


