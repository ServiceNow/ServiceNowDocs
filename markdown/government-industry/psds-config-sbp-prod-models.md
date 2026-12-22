---
title: Configure a Social Benefits Playbook Product Model
description: Create one or more product models to represent the social benefit programs your agency offers, so you can define and manage them centrally.Configure the product model form by adding or removing fields to capture the attributes of each social benefit program. Product models let you define the benefit, link services, create workflows, and generate reports.Create a product model that defines the attributes of a social benefits program.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-config-sbp-prod-models.html
release: brazil
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 3
breadcrumb: [Social Benefits Playbook, Playbooks and Solutions, Configure agent workspaces, Configure, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
solution_area: CRM and Industry
solution_area_id: SOLU001
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure a Social Benefits Playbook Product Model

Create one or more product models to represent the social benefit programs your agency offers, so you can define and manage them centrally.

A product model is a specific version or configuration of a product. Build hierarchical product models that represent the set of social benefit programs your agency offers, such as nutrition assistance, temporary financial assistance, unemployment insurance, or vocational training, and to define relationships between models. Product models give agents and constituents a shared view of the agency's offerings. In the Government Service Portal, constituents can view programs they are eligible for, enrolled in, or modifying, and can open request cases to change their enrollment. You can also use product models to define benefits, link services, create workflows, and generate reports.

## Configure the product model form for the Social Benefits Playbook

Configure the product model form by adding or removing fields to capture the attributes of each social benefit program. Product models let you define the benefit, link services, create workflows, and generate reports.

### Before you begin

Role required: admin

**Note:** The default scope is **Global**. Set the application scope to Social Benefits Playbook by selecting the application picker \(\[Omitted image "globe-fill-24.svg"\]\) in the Unified Navigation bar, then **Application Scope** &gt; **Social Benefits Playbook**.

**Important:** Create social benefit applications in the Social Benefits Playbook scope. This scope lets you use the PSDS security capabilities, including predefined roles.

### Procedure

1.  In the Unified Navigation bar, enter `sn_ent_social_benefit_model.do`, and select **Enter**.

2.  Select the Additional actions icon, then select **Configure** &gt; **Form Layout**,

3.  On the modal pop-up, select **Not Now**.

4.  Select **Edit this section in Expanded Model and Asset Classes**.

5.  Add the following fields to the form:

    -   Applicant Type
    -   Benefit Frequency
    -   Benefit Type
    -   Cost
    -   Customer Visible
    -   Reporting Frequency
    -   Requires Interview
6.  Remove the following fields from the form:

    -   Asset Tracking Strategy
    -   Asset Tracking Unit
    -   Life Cycle Stage
    -   Life Cycle Stage Status
    -   Model Categories
7.  Select **Save**.


### Result

The Social benefit model form displays the chosen attributes and fields that are to be captured for the benefit program.

### What to do next

Use the newly-configured product model form to define your product model using the fields. For more information, see [Define the Social Benefits product model in Social Benefits Playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-sbp-prod-models.md)

## Define the Social Benefits product model in Social Benefits Playbook

Create a product model that defines the attributes of a social benefits program.

### Before you begin

Role required: admin

### About this task

Government agencies that administer social benefit programs typically operate multiple programs concurrently. Product models provide a structured way to model each program and map it to the appropriate set of services. Create one product model for each social benefit program that your agency offers, then use service definitions to map to the associated services.

### Before you begin

Role required: admin

Verify the scope is set to Social Benefits Playbook application scope. Verify that the product model form has been configured. For more information on configuring the product model form, see [Configure the product model form for the Social Benefits Playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-sbp-prod-models.md).

### Procedure

1.  On the Social benefit model form, fill in the fields.

    |Product Model Form Field|Description|
    |------------------------|-----------|
    |Name|Name of the benefit program|
    |Status|Status of the benefit program|
    |Short Description|Brief description of the benefit program.|
    |Applicant type|Type of applicant that can submit for the benefit program.|
    |Benefit Frequency|How often the benefit will be sent out to recipients.|
    |Benefit Type|The amount of the benefit to be paid out at the above frequency.|
    |Cost|The amount of the benefit to be paid out at the above frequency. As an admin, you can create a benefit flow that enables adjustments to be made based on household size, disability payments, and household expenses. For more information, see.|
    |Customer Visible|Whether this benefit program will be visible on the constituent-facing benefits portal.|
    |Reporting frequency|How often the benefit?|
    |Requires Interview|Whether the benefit case requires an interview to verify benefits.|

    **Note:** The Cost field represents the base benefit amount for this social benefit program.

2.  Select **Submit**.


### Result

The Nutrition Assistance product model is created, and you can now use service definitions to map the product model to its associated services.

### What to do next

Create a service definition for all the services nested until this product model, with each separate definition linking a public offering. For more information, see [Configure a service definition for a Social Benefits service](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-sbp-service-definitions.md).

