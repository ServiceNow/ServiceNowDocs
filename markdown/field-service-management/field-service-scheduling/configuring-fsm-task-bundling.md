---
title: Configuring Task Bundling
description: Bundle work order tasks to keep similar tasks together.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/field-service-management/field-service-scheduling/configuring-fsm-task-bundling.html
release: australia
product: Field Service Scheduling
classification: field-service-scheduling
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Additional scheduling configuration options, Setting up a Field Service scheduling method, Configure, Field Service Management]
---

# Configuring Task Bundling

Bundle work order tasks to keep similar tasks together.

Field Service Task Bundling enables admins and dispatchers to create, assign, and manage work order task bundles. Admins can also configure policies and rules to bundle tasks automatically. Task bundles are groups of work order tasks. Task bundles work similarly to work order tasks and can be dynamically scheduled or route optimized in the same way.

## Activation

For information about activating the Field Service Task Bundling plugin \(com.snc.fsm\_task\_bundle\), see [Activate Field Service Task Bundling](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/field-service-scheduling/activate-work-order-task-bundling.md).

## Manual task bundling

Admins and dispatchers can bundle work order tasks so that agents can track and complete related tasks together instead of individually. For more information, see [Bundling work order tasks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/field-service-scheduling/task-bundling-fsm.md) and [Create a work order task bundle](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/field-service-scheduling/create-work-order-task-bundle.md).

## Dynamic task bundling

Admins can configure dynamic bundling policies and rules to bundle work order tasks automatically. For more information, see [Dynamic task bundling](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/field-service-scheduling/dynamic-task-bundling.md).

## Bundling during Dynamic Scheduling

Admins can enable the **Dynamic Bundling before Dynamic Scheduling** \(**com.snc.dynamic.scheduling.bundle\_before\_scheduling**\) property. When enabled, Dynamic Scheduling and Auto Assign check whether a work order task can be bundled before assigning it to an agent.

## Components

For a detailed list of components added by Field Service Task Bundling, see [Field Service Task Bundling components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/task-bundling-components.md).

