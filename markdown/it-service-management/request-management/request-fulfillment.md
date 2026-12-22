---
title: Service Catalog request fulfillment
description: Define how requests for catalog items are approved, assigned, and fulfilled using Workflow Studio flows, workflows, or execution plans.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/request-management/request-fulfillment.html
release: brazil
product: Request Management
classification: request-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure, Request Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Service Catalog request fulfillment

Define how requests for catalog items are approved, assigned, and fulfilled using Workflow Studio flows, workflows, or execution plans.

Preparing to fulfill catalog item requests involves the following activities.

-   Set up fulfillment groups to assign to tasks.
-   Define the fulfillment processes using Workflow Studio flows, workflows, or execution plans.
-   Assign the fulfillment process to catalog items.

## Using Workflow Studio flows

The Workflow Studio application enables process owners to automate work, such as approvals, tasks, and notifications, without having to code. Build multi-step flows from reusable components. For more information, see [Exploring Workflow Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/exploring-workflow-studio.md).

## Using workflows

Workflows provide greater flexibility than execution plans, which are linear. Workflows enable different paths to the end of the process. For example, an approver can reject a request, ending the process. If the request is approved, the process continues through fulfillment to the end of the process.

Use the Workflow Editor to define fulfillment workflows. The Workflow Editor offers the following features.

-   Edit workflows graphically.
-   Modify activities and conditions.
-   Define transitions between workflow activities.
-   Summarize workflow progress through stages.
-   Validate workflows to identify potential problems.
-   Publish workflows for other users.

-   **[Service catalog workflows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/request-management/c_ServiceCatalogWorkflowDefinition.md)**  
Modify the two default service catalog workflows or create more in the Graphical Workflow Editor. Workflows support domain separation.
-   **[Execution plans](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/request-management/c_ExecutionPlans.md)**  
An execution plan describes how a catalog item is procured, configured, and installed.
-   **[Service catalog checkout models](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/request-management/c_EnableATwoStepCheckout.md)**  
The service catalog uses one-step checkout by default. Administrators can enable two-step checkout and control how the delivery address is populated.
-   **[Create a catalog request from another flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/request-management/create-request-from-other-flow.md)**  
Create a catalog request from another flow, such as an incident, and associate it with the parent record to track related requests and incidents.
-   **[Configure a parent mapping for a request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/request-management/configure-mapping-for-request.md)**  
Configure a mapping that associates a parent record, such as an incident, with a request record.
-   **[State closure in the request fulfillment execution plan](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/request-management/state-closure-request.md)**  
State closure for a catalog item request depends on the state of its catalog tasks, requested items, and request. It applies only to execution flows.
-   **[View request notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/request-management/view-request-notification.md)**  
View the request notifications sent during catalog request life-cycle events to recipients, including Employee Center and ITIL users.

**Parent Topic:**[Configuring Request Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/request-management/configuring-request-management.md)

