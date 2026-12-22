---
title: Forms
description: Learn how the CSM Agent Workspace form functions with CSM Configurable Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/customer-service-management/migration-forms.html
release: australia
topic_type: concept
last_updated: "2026-10-25"
reading_time_minutes: 1
breadcrumb: [Migrate Agent Workspace features to CSM/FSM Configurable Workspace, Migrate from Agent Workspace to CSM/FSM Configurable Workspace, CSM Configurable Workspace, Organize agent workspaces, Configure, Customer Service Management]
---

# Forms

Learn how the CSM Agent Workspace form functions with CSM Configurable Workspace.

The form is the user interface where agents do most of their work. CSM Agent Workspace form configurations work in both workspaces and need minimal customization in CSM Configurable Workspace.

## Form parameters

Form mapping doesn't directly correspond between CSM Agent Workspace form components and CSM Configurable Workspace form components. CSM Agent Workspace components are hard-coded with the form and incorporate everything on the form including the form header, UI action bar, Activity stream, the sidebar, etc. In CSM Configurable Workspace, these features are separate components.

## Verify form components after migration

Open a case record in CSM Configurable Workspace and confirm that the following components appear correctly. Repeat the check for interaction records and any other record types that your agents use regularly.

-   The form header appears at the top of the record with the correct fields. If it's missing, see [Form headers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-form-headers.md).
-   UI action buttons appear on the form. If they're missing, see [UI Action Bar](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-form-ui-actions.md).
-   The activity stream appears, and agents can post work notes and communicate with customers. If it's missing, see [Activity stream](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-activity-stream.md).
-   The contextual sidebar appears. If it's missing, see [Contextual side panel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-contextual-side-panel.md).

