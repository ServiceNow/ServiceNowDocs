---
title: Plan the migration from CSM Agent Workspace to CSM Configurable Workspace
description: Some configurations work in CSM Configurable Workspace without modification, some are different, and some aren't supported. Understand the full scope of the migration before you start.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/customer-service-management/migration-plan.html
release: australia
topic_type: concept
last_updated: "2026-11-13"
reading_time_minutes: 7
breadcrumb: [Migrate from Agent Workspace to CSM/FSM Configurable Workspace, CSM Configurable Workspace, Organize agent workspaces, Configure, Customer Service Management]
---

# Plan the migration from CSM Agent Workspace to CSM Configurable Workspace

Some configurations work in CSM Configurable Workspace without modification, some are different, and some aren't supported. Understand the full scope of the migration before you start.

Reproducing CSM Agent Workspace exactly as it was doesn't take advantage of the improvements in CSM Configurable Workspace.

**Note:** Because CSM Agent Workspace and CSM Configurable Workspace can coexist on the same instance, you can pilot the new workspace with a smaller agent group before switching everyone over.

## Check which configurations carry over

|Configuration|What happens when you migrate|Action required|
|-------------|-----------------------------|---------------|
|[Ribbons](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-form-ribbons.md)|Ribbon settings are shared between both workspaces. Add ribbon settings to a ribbon configuration for them to appear in CSM Configurable Workspace.|Works in both \(minimal customization\)|
|[Form headers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-form-headers.md)|Existing form headers are accessible without modification but must be linked to the CSM Configurable Workspace configuration. A base system configuration record is provided.|Works in both \(minimal customization\)|
|[Lists and list categories](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-lists.md)|List configurations carry over. In CSM Configurable Workspace, you set audience access in the M2M Applicability List \[sys\_ux\_applicability\_m2m\_list\] table.|Works in both \(minimal customization\)|
|[Agent Assist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-agent-assist.md)|Agent Assist settings carry over.|Works in both \(minimal customization\)|
|[Forms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-forms.md)|Workspace form configurations work in both workspaces and need minimal customization.|Works in both \(minimal customization\)|
|[Declarative actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-form-declarative-actions.md)|Declarative action form configurations work in both workspaces and need minimal customization.|Works in both \(minimal customization\)|
|[Customer Central](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-custom-central.md)|In CSM Configurable Workspace, Customer Central is available on interaction, case, account, contact, and consumer records.|Works in both \(minimal customization\)|
|Playbook action cards|Declarative action playbook cards work in both workspaces and need minimal customization.|Works in both \(minimal customization\)|
|Search sources|Existing search source configurations work in both workspaces and need minimal customization.|Works in both \(minimal customization\)|
|[Service catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/csm-config-workspace-set-up.md)|Agents can submit service catalog requests on behalf of customers from within CSM Configurable Workspace. For the steps, see [Verify service catalogs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-plan.md). Encourage self-service, and reserve agent-submitted requests for exceptional scenarios.|Needs migration or customization|
|Form templates|Configure form templates in CSM Configurable Workspace. Decide which form templates agents need, including the fields to prepopulate, the conditions to meet, and the users or groups who can access each template. To choose fields to prepopulate, identify the ones agents use most. Tables with standard fields, such as Order and Major Case, are good candidates for prepopulation.|Needs migration or customization|
|[Response templates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-response-templates.md)|Response templates are available in CSM Configurable Workspace.|Needs migration or customization|
|[Highlighted values](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-form-highlights.md)|Highlighted values aren't linked to the CSM Configurable Workspace configuration automatically. They don't appear until you complete the migration steps.|Needs migration or customization|
|[New Record menu](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-new-record-menu.md)|CSM Configurable Workspace doesn't use the New Record Menu Item \[sys\_aw\_new\_menu\_item\] table. Rebuild the menu using the **chrome\_tab** UX page property.|Needs migration or customization|
|[Landing pages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-landing-pages.md)|CSM Agent Workspace uses a scaled-down version of UI Builder. In CSM Configurable Workspace, configure landing pages in UI Builder.|Needs migration or customization|
|[UI actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-form-ui-actions.md)|UI actions must have the **Format for Configurable Workspace** check box selected before they appear.|Needs migration or customization|
|[Chrome header settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-chrome-header.md)|CSM Agent Workspace uses check boxes on the workspace record. CSM Configurable Workspace uses the **chrome\_header** UX page property in JSON.|Needs migration or customization|
|[Form layout](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-form-layout.md)|Review existing form layouts and set or create a view specifically for the workspace.|Needs migration or customization|
|[Contextual side panel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-contextual-side-panel.md)|Re-evaluate the use case for which the contextual side panel was created for CSM Agent Workspace.|Needs migration or customization|
|[Client scripting](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-client-scripts.md)|Client scripting is different in CSM Configurable Workspace and needs migration or customization.|Needs migration or customization|
|UI policies|UI policies are different in CSM Configurable Workspace and need migration or customization.|Needs migration or customization|
|Workspace modules|Workspace modules are different in CSM Configurable Workspace and need migration or customization.|Needs migration or customization|
|Modals|Modals work differently in CSM Configurable Workspace.|Needs migration or customization|
|DOM manipulation|Not supported.|Not supported|
|Jelly scripting|Jelly scripting works differently. UI macros, UI pages, and formatters that use Jelly scripting don't appear in CSM Configurable Workspace. Rebuild them in UI Builder through a page collection page.|Needs migration or customization|

**Note:** Form headers and ribbons share the same table in both workspaces, so a change to them affects both workspaces.

## Verify service catalogs

**Procedure**

1.  Navigate to **All** &gt; **Service Portal** &gt; **Portals**.
2.  Open **Service Workspace Portal**.
3.  Check that the **Catalogs** related list includes the catalogs your agents need.
4.  Optional: To make another catalog available, add it to the **Catalogs** related list.

    If you can't edit the **Catalogs** related list, switch to the **Service Catalog - Service Workspace** application.


## Major Case Management

If your agents use Major Case Management in CSM Agent Workspace, decide whether they need to access it from CSM Configurable Workspace and whether its lists, filters, fields, processes, and access controls need updates, so that major case managers don't have to switch between the Core UI and the workspace. Use manager-specific lists and form layouts so that major case managers don't see information that's more relevant to agents. For more information, see [Configure major issue management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/configure-major-issue-management.md).

## Set migration goals and design the workspace for agents

Define what you want your agents to achieve before you configure anything, and use those goals to guide every configuration decision. Agents know which parts of CSM Agent Workspace slow them down and which parts they rely on, so involve agents or team leads when you set goals.

Define the key performance indicators \(KPIs\) that you're optimizing for, such as first contact resolution rate, average handle time, and customer satisfaction \(CSAT\) scores. Make sure that each workspace element you configure, such as lists, landing pages, and Agent Assist features, aligns with these KPIs.

-   Map each goal to a specific feature in CSM Configurable Workspace before you start migrating.
-   Outline the agent experience and what each page should look like. Prototype the design with agents, test it, and iterate.
-   Define your agent groups, such as frontline agents and team managers, and identify whether each group needs a different page layout or different features. You use these groups to set up audiences in UI Builder. Create a separate page variant only for groups that work very differently, because each variant adds ongoing maintenance work.

|Goal|Configuration to prioritize|
|----|---------------------------|
|Reduce the average resolution time for high-priority cases|Add a gauge visualization to the [landing page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-landing-pages.md) that shows the percentage of cases that met their SLAs over the past seven days.|
|Reduce case creation time|Set up the [New Record menu](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-new-record-menu.md). Configure form templates to prepopulate common fields.|
|Tailor the workspace per agent group|Create [landing page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/customer-service-management/migration-landing-pages.md) variants in UI Builder. For example, create an agent landing page that shows assigned cases and an agent manager landing page that shows team-level analytics.|

