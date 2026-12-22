---
title: Understand what changes when you move from Agent Workspace to CSM/FSM Configurable Workspace
description: Understanding the key differences helps you plan your migration and set realistic expectations before you start.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/customer-service-management/migration-understand-changes.html
release: australia
topic_type: concept
last_updated: "2026-10-25"
reading_time_minutes: 2
breadcrumb: [Migrate from Agent Workspace to CSM/FSM Configurable Workspace, CSM Configurable Workspace, Organize agent workspaces, Configure, Customer Service Management]
---

# Understand what changes when you move from Agent Workspace to CSM/FSM Configurable Workspace

Understanding the key differences helps you plan your migration and set realistic expectations before you start.

CSM Configurable Workspace uses the Next Experience UI and the full UI Builder. Some configurations from CSM Agent Workspace work without modification, some are different, and some aren't supported.

**Note:** CSM Agent Workspace is considered legacy and is no longer supported or available for new activation, beginning in the Washington release. No new features or updates are planned for CSM Agent Workspace. Migrate to CSM Configurable Workspace as soon as possible.

## What changes for your agents

In CSM Agent Workspace, agents work in a separate browser window that can't share branding or navigation with the rest of the platform. They have limited ability to customize their view.

After migration, agents work in a single interface within the Next Experience UI. They get a tabbed, multi-record view with Now Assist features such as case summaries and chat and email response recommendations, plus AI-based recommended actions. You can tailor the workspace to each agent group using UI Builder.

## Key differences between the workspaces

|Capability|CSM Agent Workspace|CSM Configurable Workspace|
|----------|-------------------|--------------------------|
|UI components and page variants|Uses a limited version of UI Builder. You can't create non-landing pages or page variants, or edit component properties.|Uses the full UI Builder to tailor the workspace for multiple agent groups. Provides highly customizable components for page layouts, content, data visualization, messaging, and navigation.|
|Agent experience|UI actions and modals are the primary interaction methods.|Supports contextual side panels, tabs, and additional interactive functionality.|
|Next Experience UI and branding|Can't inherit branding or theming from the Next Experience UI. Operates in a separate browser window.|Integrates with the Next Experience UI and theming. Works with Unified Navigation, so no separate browser window is required.|
|Compatibility and support|No further enhancements. App Engine Studio apps can't integrate with CSM Agent Workspace.|Receives store app updates. Included as a core CSM product feature with all CSM SKUs. App Engine Studio apps generate a configurable workspace when you create a workspace experience.|

For a full feature overview, see [CSM Configurable Workspace features](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/csm-workspace-feature-overview.md). To see the action required for each configuration, see [Plan the migration from CSM Agent Workspace to CSM Configurable Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-plan.md). Some capabilities that are new in CSM Configurable Workspace and aren't part of the core migration steps are covered in [Go live with CSM/FSM Configurable Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-go-live.md).

