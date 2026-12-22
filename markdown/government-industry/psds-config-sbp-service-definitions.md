---
title: Configure a service definition for a Social Benefits service
description: Create a service definition for a social benefit service, and associate it with an existing product model.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-config-sbp-service-definitions.html
release: brazil
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 2
breadcrumb: [Social Benefits Playbook, Playbooks and Solutions, Configure agent workspaces, Configure, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure a service definition for a Social Benefits service

Create a service definition for a social benefit service, and associate it with an existing product model.

## About this task

Government agencies that administer social benefit programs typically operate multiple programs concurrently. Service definitions provide a structured way to model each program and map it to the appropriate set of services. As an agency administrator, you can create service definitions that reference your agency's service product models, with each separate definition linking a public offering \(for example, a benefit program\) to the constituent-facing support services available under it, such as new benefit applications and renewal applications.

Service definitions are records that store the details about a service provided to end constituents. Create a service definition for each social benefit service that your agency supports. For example, if your agency offers a nutrition assistance program that your constituents must apply to, renew their benefits for, or appeal a decision for, you can create a service definition for each of these individual actions, after you have created a product model for the program itself.

## Before you begin

Role required: admin

Define the product model for the Social Benefits program your agency is offering. For information on how to define a product model in Social Benefits Playbook, see [Configure a Social Benefits Playbook Product Model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-sbp-prod-models.md).

## Procedure

1.  Navigate to **All** &gt; **Customer Service** &gt; **Administration** &gt; **Service Definitions**.

2.  Select **New**.

3.  Complete the following fields:

    |Field|Value|
    |-----|-----|
    |Name|Enter the name of the service definition.|
    |Table|Select the case table that a case created by this service definition will map to. In this instance, select Social Benefits Case \(sn\_gsm\_social\_benefits\_case\).|
    |Customer service type|General|
    |Default table field values|Select **Product**, then select the product model you want to associate this service definition to.|

4.  Right-select the form header, then select **Save**.

5.  In the **Product Service Relationships** related list, select **New**.

6.  In the **Product** field, enter the product model you want to associate this service definition to, then select **Submit**.

7.  On the Service Definition form, select **Update**.


## Result

A service definition is created, displaying the details about the social benefit program that is being offered to your constituents, and is associated with the Nutrition Assistance product model.

To update this service definition record at any time, navigate to **All** &gt; **Customer Service** &gt; **Administration** &gt; **Service Definitions**, and select the service definition record you wish to edit. Make any necessary changes, then select **Update**.

## What to do next

Repeat this procedure for all service definitions associated with services your agency is providing. Once all service definitions are created, assign user personas, and create a user group for the **Propose Decision** playbook activity, so that the constituent’s eligibility determination can be routed to the appropriate people for final approval. For more information, see [Configure approver groups for benefit eligibility determination in Social Benefits Playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-sbp-approver-group.md).

