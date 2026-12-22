---
title: Service Level Management concepts
description: The ServiceNow Service Level Management \(SLM\) application helps you oversee and control the services within the organization.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/service-level-management/service-level-management-concepts.html
release: brazil
product: Service Level Management
classification: service-level-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Exploring Service Level Management, Service Level Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Service Level Management concepts

The ServiceNow® Service Level Management \(SLM\) application helps you oversee and control the services within the organization.

Service Level Managers are responsible for a set of agreements between a service provider and customer that define the scope, quality, and speed of the services being provided. SLM sets customer expectations for service delivery within a defined timescale. It also enables monitoring when service levels are not met.

SLM offers the following features:

-   Service Level Agreement \(SLA\) definitions
-   Task SLAs
-   Integration with other ServiceNow plugins

## Service level agreement \(SLA\) roles

Assign SLA roles so that users can perform all necessary actions. The roles are described in the following table.

|Role|Definition|
|----|----------|
|sla\_admin|Provides full administrative rights to SLM. Users who have the sla\_admin role can configure SLM properties, run SLA repair, view the SLA Overview dashboard, and manage SLA definitions. They can associate existing workflows or schedules to SLA definitions, but are unable to create workflows. The additional roles required to create workflows or schedules must be granted explicitly. See [Base system roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/r_BaseSystemRoles.md) for more information.|
|sla\_manager|Lets users define SLA definitions, view SLA repair logs, and view the SLA Overview dashboard. Does not let users change SLM property values or define SLA condition types.|

## Service level agreement \(SLA\) definitions

Use the SLA definition record to define a specific set of criteria that result in an SLA being generated. Define some of the following parameters:

-   Table: The task table that the SLA is defined for.
-   Duration: The time duration in which the service must be provided to the customer.
-   Schedule: The schedule, which indicates valid working and non-working days that the service provider follows to deliver the service. The selected schedule is used to determine when the SLA breaches.
-   Conditions: The conditions under which the SLA starts, pauses, stops, or resets.

## Task SLA definitions

When an SLA definition is triggered against a particular task, a task SLA record is generated. The record contains all tracking data for that SLA. For example, if an SLA definition exists for P1 incidents, a task SLA record attaches to the P1 incident record and captures all associated data. A single task can have multiple task SLA records when many definitions apply.

**Note:** This feature is available only in new instances starting with Jakarta or a later release. The Problem Management Best Practice – Jakarta plugin \(com.snc.best\_practice.problem.jakarta\) plugin must be activated.

On the Task SLA form, you can also select the target for the SLA: **Response**, **Resolution**, or **None**.

## Integration with other ServiceNow plugins

The following plugins introduce extra functionality within SLM:

-   SLA Contract Add-on
-   Service Portfolio Management - SLA Commitments

## SLM template support in App Engine Studio

Application templates support Service Level Management tables to be included when creating templates from applications in App Engine Studio. The SLM tables that can be included in templates are:

-   SLA Definition \[contract\_sla\]
-   Service Offering SLA \[service\_offering\_sla\]
-   SLA timer configuration \[sla\_timer\_config\]
-   SLA timer configuration mapping \[sla\_timer\_config\_mapping\]

**Parent Topic:**[Exploring Service Level Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/service-level-management/exploring-slm.md)

