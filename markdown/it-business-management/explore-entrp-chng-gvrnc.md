---
title: Exploring Enterprise Change Governance
description: Enterprise Change Governance connects demand intake and project delivery to risk assessment and audit evidence in Integrated Risk Management. You can govern changes that require enhanced oversight, and capture evidence of that governance, in one place.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/explore-entrp-chng-gvrnc.html
release: brazil
topic_type: concept
last_updated: "2026-12-11"
reading_time_minutes: 2
keywords: [Enterprise Change Governance, governed change, Evidence Container, risk assessment project]
breadcrumb: [Enterprise Change Governance, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Exploring Enterprise Change Governance

Enterprise Change Governance connects demand intake and project delivery to risk assessment and audit evidence in Integrated Risk Management. You can govern changes that require enhanced oversight, and capture evidence of that governance, in one place.

## Enterprise Change Governance overview

Regulated organizations must govern changes that are significant enough to require enhanced oversight. Those changes need a formal risk assessment, control evidence, and an audit trail.

Enterprise Change Governance treats the project that delivers the change as the unit of governance. The project carries its own risk assessment, controls, and evidence, which suits both operating models:

-   **Project-centric**

    Each project is a standalone governance unit with no parent entity.

-   **Product-centric**

    Each project links to a parent product entity in Integrated Risk Management, which accumulates project history into a product-level risk picture.


Linking a project to a product entity is optional. When a governed project has a product set, the Product entity is created for you. Product behavior in Integrated Risk Management does not change when you link a project to it.

## Benefits

-   Record governance status on demands and projects with a single field, and carry that status forward when a demand is promoted.
-   Assess the change at intake, using an assessment template matched to the demand.
-   Apply the risk assessment, controls, and evidence capabilities of Integrated Risk Management to projects without leaving Project Workspace.
-   Review dependencies, change controls, assessments, and risks for a governed project from one view.

## Enterprise Change Governance users

-   **Administrator**

    Installs the application, maps Smart Assessment templates to demands, and selects the risk assessment methodology.

-   **Demand manager**

    Sets the **Governed Change** value on the demand and reviews the assessment result.

-   **Project manager**

    Works in the Evidence Container view, creates risk assessment projects, and reviews risk exposure on the heat map.

-   **Risk manager**

    Reviews enterprise risks and risk assessment projects for governed projects.

-   **Auditor**

    Reviews the enterprise risks recorded for a governed project.


## Enterprise Change Governance workflow

Governing a change follows this sequence.

1.  A demand receives a Smart Assessment. The template mapping that an administrator configures determines which assessment template applies.
2.  Someone sets the **Governed Change** field on the demand. This field is set manually.
3.  When the demand is promoted to a project, the project inherits the **Governed Change** value.
4.  A governed project is published to Integrated Risk Management as a Project entity. Linking that entity to a product entity is optional.
5.  The governed project opens in the Evidence Container view in Project Workspace.
6.  The project manager creates a risk assessment project using the configured risk assessment methodology.
7.  The project manager reviews project risk on the **Risk Heatmap** tab.

## Dependencies

Enterprise Change Governance requires Demand Management, Financial Planning for PMO, and Project Workspace.

The following applications are needed only for the capabilities that depend on them. Integrated Risk Management is needed for risk assessment and evidence, Smart Assessments for assessing demands at intake, and Strategic Planning Workspace for governing planning items.

The application is delivered by the Enterprise Change Governance plugin \(com.snc.spm\_governed\_change\_mgmt\) in the sn\_spm\_gov\_chg\_mgt application scope.

Entity type entries are added only when the sn\_grc plugin is present on the instance.

