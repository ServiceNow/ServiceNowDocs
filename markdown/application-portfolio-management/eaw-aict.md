---
title: Super Intelligence Control Tower integration with Enterprise Architecture
description: View and manage the AI systems associated with a business application from the Enterprise Architecture Workspace to understand AI risk and governance status as part of your broader application portfolio.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-portfolio-management/eaw-aict.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 10
keywords: [AI governance, business applications, enterprise architecture, AI systems, portfolio management, AI steward, risk classification, lifecycle management, enterprise architecture workspace]
breadcrumb: [Exploring the application portfolio, Exploring Portfolio list view, Explore, Enterprise Architecture Workspace, Enterprise Architecture]
solution_area: IT
solution_area_id: SOLU055
---

# Super Intelligence Control Tower integration with Enterprise Architecture

View and manage the AI systems associated with a business application from the Enterprise Architecture Workspace to understand AI risk and governance status as part of your broader application portfolio.

## Key benefits of Super Intelligence Control Tower integration with Enterprise Architecture

The integration between the Super Intelligence Control Tower and business applications is built around four core themes:

-   Unified AI governance: Connect AI oversight to your technology portfolio as an integrated capability. You can make AI governance decisions with full awareness of the business applications they affect.
-   Business context for AI: AI governance without business context is incomplete. AI stewards can see the applications, owners, and business impact tied to every AI system they govern, enabling better-informed decisions on approval, risk classification, and accountability.
-   Portfolio-wide AI visibility: Enterprise architects get AI adoption and governance status surfaced directly in their existing workflows — no context switching required. An enterprise architect responsible for hundreds of business applications can see exactly which ones are using AI, and whether that AI has been approved.

## Why AI systems are connected with business applications

Enterprise Architecture manages business applications by tracking their costs, business value, functional fitness, and risk. AI systems embedded in or supporting those applications introduce a new category of risk — one that requires dedicated governance beyond what traditional Enterprise Architecture covers. Without visibility into which AI systems are associated with each business application, an enterprise architect can't form a complete picture of that application's risk profile. This includes conformance and operational dependencies.

At the same time, Super Intelligence Control Tower governs AI systems through their full lifecycle — from onboarding and risk assessment through build, test, and deployment. However, AI governance is most effective when AI systems are understood in their business context: which applications depend on them, which business processes they support, and what the organizational impact would be if they were changed or decommissioned. That context lives in the Enterprise Architecture Workspace.

The integration between the Enterprise Architecture and Super Intelligence Control Tower addresses both gaps. Enterprise architects can assess AI risk at the application level. AI stewards can ground governance decisions in business impact. Together, they give your organization a unified view of AI activity that spans both the application portfolio and the AI asset inventory.

The connection between AI systems and business applications enables you to:

-   Track total cost of ownership: Track AI systems related budgets at a business application level
-   Track ownership and accountability: Track AI system ownership through the business application it serves
-   Track AI system impact: Track the business impact the AI system is creating by connecting the AI system's technical outputs to the business functions it supports

## Value by persona

|Persona|Before integration|After integration|
|-------|------------------|-----------------|
|Enterprise architect|I manage 500 business applications but have no idea which ones are using AI or whether that AI is approved.|I can see AI adoption across my application landscape and understand governance status from my existing workspace.|
|AI steward|I govern AI systems but don't understand their business context—who owns the applications using them, how critical they are.|I see exactly which business applications depend on each AI system and who's accountable.|

## Value for enterprise architects

The **AI systems** tab on a business application record lets enterprise architects answer questions that were previously difficult to address from Enterprise Architecture alone:

-   Which AI systems are running inside or alongside this business application?
-   Are any of those AI systems still not reviewed and pending AI Steward approval?
-   What is the governance and lifecycle status of each AI system this application depends on?
-   If this application is being rationalized or retired, which AI systems will be affected?
-   What is the AI adoption picture across my entire application portfolio, and where are the governance gaps?

Because the **AI systems** tab surfaces data directly from Super Intelligence Control Tower, enterprise architects don't have to switch workspaces or contact the AI governance team to get these answers. The AI system's lifecycle phase, state, lifecycle status, and risk classification are all visible from the business application record.

## Value for AI stewards and AI asset owners

Super Intelligence Control Tower tracks AI systems through four lifecycle stages: onboard, assess, build and test, and deploy. At each stage, governance decisions — such as risk classification, conformance review, and approval — benefit from knowing the business context of the AI system being evaluated.

Without this integration, an AI steward reviewing a submitted AI system sees only its technical attributes. They have no visibility into which business applications depend on the system, who owns those applications, or how critical those applications are to the organization.

By associating AI systems with business applications, AI Stewards and AI Asset Owners gain visibility into the business scope of each AI system before they begin governance activities. This reduces the risk of approving or escalating an AI system without a context of which business processes and applications it affects.

The business application associations on an AI system record also support audit readiness. During an AI risk assessment or conformance review, you can show which business applications an AI system supports. Demonstrating that those applications are active, non-retired, and within scope is a key part of the evidence trail.

## Managed and unmanaged AI systems

AI systems in the **AI systems** tab appear under one of two sections:

-   **Managed**

    AI systems that an AI Steward has reviewed or that an AI Steward is reviewing. Super Intelligence Control Tower actively governs and tracks managed systems through their lifecycle.

-   **Unmanaged**

    AI systems created in Super Intelligence Control Tower that users have not yet submitted for AI Steward review and have not entered the governance lifecycle.


Both sections are visible on the business application record. Enterprise architects can see the AI systems that have cleared governance review and those still awaiting it. An application with several unmanaged AI systems warrants closer attention during portfolio assessments and rationalization exercises.

The tab displays the following information for each AI system:

|Column|Description|
|------|-----------|
|Display name|The name of the AI system.|
|Provider|The organization or vendor that provides the AI system.|
|Vendor|The technology vendor associated with the AI system.|
|Managed by|The role responsible for managing the AI system, such as AI Asset Owner.|
|Lifecycle phase|The current phase in the AI system lifecycle: New, Assess, Build and test, or Deploy.|
|State|The current state of the AI system record, such as Development.|
|Lifecycle status|The review or approval status, such as AI steward review.|
|Risk classification|The risk level that AI stewards assign to the AI system during governance review.|

## How associations are created

Enterprise Architecture supports domain separation at the data level. If your instance uses domain separation, such as a managed service provider hosting multiple client tenants, the available business applications reflect the domain hierarchy. You can select business applications in the global domain and in the domain you're currently operating in. Viewing the association from a parent domain shows the AI systems and business application associations created in that domain and in all of its child domains. A child domain's view shows only its own associations.

An organization has a business application in the global domain and two business applications, one each in the Domain A and Domain B child domains. A user operating in Domain A can associate an AI system with the global business application, the Domain A business application, or both. The user can't select the Domain B business application. A user at the parent domain can see the AI system associations created in both Domain A and Domain B. These associations are rolled up together wherever they involve the shared global business application.

Users associate an AI system with a business application in one of two ways:

-   A user submits the **Request an AI Use Case** catalog item in the service portal and selects one or more business applications in the **Business Applications** field. Use this intake path because it creates the AI system record in Super Intelligence Control Tower and establishes the business application association in a single step.

    **Note:** The **Business application** field is only displayed on the service catalog page for the AI system use case if the Enterprise Architecture for Super Intelligence Control Tower plugin \(`com.sn_ea_aict`\) is installed. This plugin installs automatically when you install the Super Intelligence Control Tower Core plugin at the required version. If your instance does not meet the minimum version, or if the Enterprise Architecture for Super Intelligence Control Tower plugin is not installed, the Business application field does not appear on the form. For version requirements and what to expect if your Enterprise Architecture Workspace, AI Risk and Compliance, and Control Tower Core plugins are upgraded out of sync, see [Enterprise Architecture for AICT plugin installation and upgrade considerations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-ea-common-upgrade-considerations.md).

    For information on how to create an AI use case, see [Request an AI use case](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/request-ai-system.md) or [Create AI system assets](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/create-ai-system-assets-newexperience.md).

    For information on the Request an AI use case form fields, see [Request an AI use case form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/request-ai-system-form.md).

-   A user with the APM user \(sn\_apm.apm\_user\) role manually adds an AI system from the **AI systems** tab on a business application record in the Enterprise Architecture Workspace. Use this to associate AI systems that were not submitted through the service portal intake form. For information, see [Add an existing AI system to a business application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-portfolio-management/eaw-add-ai-system-to-ba.md).

Only active business applications are available for association. The system automatically excludes business applications with a status of Retired or a lifecycle stage of End of Life. The associations on an AI system record reflect only applications that are currently in scope for portfolio management.

Removing an AI system association from a business application record does not delete the AI system record from Super Intelligence Control Tower. The AI system continues through its governance lifecycle independently of its application associations.

If you activated the Super Intelligence Control Tower and Enterprise Architecture Workspace integration on a Enterprise Architecture Workspace version earlier than 10.1.3, upgrade to version 10.1.3 or later. Then run the Migrate BA Product Model Map from EA Workspace job. This job migrates existing AI system-to-business application associations to the Enterprise Architecture for Super Intelligence Control Tower plugin's data model. The job does not run automatically. For steps, see [Run the Migrate BA Product Model Map job](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-portfolio-management/eaw-run-migrate-ba-product-model-map-job.md).

## Viewing associated business application in Super Intelligence Control Tower

The association between AI systems and business applications is bidirectional. To view linked business applications in Super Intelligence Control Tower, navigate to **Workspaces** &gt; **Super Intelligence Control Tower** &gt; **AI Assets** &gt; **AI systems** &gt; **Select an AI system** &gt; **Details** &gt; **Business applications**. This view is read-only in Super Intelligence Control Tower; to add or remove associations, use the **Related assets** &gt; **Business applications** &gt; **AI systems** tab on the business application record in the Enterprise Architecture Workspace.

Enterprise architects work primarily in the Enterprise Architecture Workspace, while AI stewards work primarily in Super Intelligence Control Tower. This bidirectionality means each team sees the same associations from their own workspace. Each team can view and work with the associations without maintaining a separate record.\[Omitted image "ai-system-aict-related-list.png"\] Alt text: Business applications related list displayed for an AI system in the Super Intelligence Control Tower workspace.

## Required roles

To view the **AI systems** tab on a business application record, you must have the APM User role \(sn\_apm.apm\_user\) or higher. Users with the AI Steward \(sn\_aig.ai\_steward\) or AI Asset Owner \(sn\_aig.ai\_asset\_owner\) role can add or remove AI system associations.

**Parent Topic:**[Exploring the application portfolio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-portfolio-management/eaw-app-portfolio.md)

**Related topics**  


[Home](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-control-tower-home-page.md)

[https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-portfolio-management/eaw-exploring-the-ai-portfolio.md](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-portfolio-management/eaw-exploring-the-ai-portfolio.md)

[Remove an AI system from a business application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-portfolio-management/eaw-unassign-ai-system-from-ba.md)

[View AI system details from a business application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-portfolio-management/eaw-view-ai-system-in-aict-from-ba.md)

[Exploring the AI Portfolio tab on the Enterprise Architecture Workspace dashboard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-portfolio-management/eaw-dashboard-exploring-ai-portfolio-tab.md)

[Run the Migrate BA Product Model Map job](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-portfolio-management/eaw-run-migrate-ba-product-model-map-job.md)

[Enterprise Architecture for AICT plugin installation and upgrade considerations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-ea-common-upgrade-considerations.md)

[Associate a business application with an AI system](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-asset-associate-business-application.md)

