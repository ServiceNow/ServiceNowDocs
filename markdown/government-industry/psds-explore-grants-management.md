---
title: Exploring Grants Management for Public Sector Digital Services
description: The Grants Management solution provides government agencies with a workflow for defining grant programs, screening applications, evaluating proposals, and communicating funding decisions. It also manages grant awards after the funding decision, through the performance period. The solution runs entirely on the ServiceNow platform.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-explore-grants-management.html
release: brazil
topic_type: concept
last_updated: "2026-06-09"
reading_time_minutes: 7
breadcrumb: [Playbooks, Playbooks and Solutions, Explore, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Exploring Grants Management for Public Sector Digital Services

The Grants Management solution provides government agencies with a workflow for defining grant programs, screening applications, evaluating proposals, and communicating funding decisions. It also manages grant awards after the funding decision, through the performance period.The solution runs entirely on the ServiceNow platform.

If you're a government agency, you can use Grants Management for Public Sector Digital Services to set up and award grants, apply for them, or both.

Grants are financial funding provided to individuals or organizations for a particular purpose, usually to fund initiatives that serve the public good. Grant-making agencies use Grants Management to create structured funding opportunities, collect and evaluate proposals from applicants, and manage award decisions and notifications — all from a single platform. Grant Program Managers stay in control of each stage, while applicants and external reviewers interact through dedicated portals.

Grants Management is a packaged application with playbooks and workflows built in to support an agency's grant portfolio at multiple levels, from portfolio-level funding programs through individual grant programs to case-level proposals and awards. Two core playbook-driven workflows power the solution:

-   **Setup Playbook** — establishes a grant program for the first time. After a program is created, you can copy and edit it for a new grant period without starting from scratch.

-   **Proposal Playbook** — supports the proposal management workflow handles the full application lifecycle for a published program, such as intake, screening and evaluation through final decision.


Grants Management uses funding programs and grant programs to separate portfolio‑level funding governance from opportunity‑level execution. Each construct serves a distinct role in the grant lifecycle and supports different users and decisions.

Grants Management 1.31 introduced rolling grant approvals. Grant program managers can propose and submit funding decisions for any scored subset of applications at any time. They don't need to wait for the entire proposal portfolio to complete merit review.

Grants Management 2.0.1 introduces award management. After the agency funds a proposal and the applicant acknowledges the result letter, the grant program manager creates an award from the result notice. The award record holds the signed grant agreement, performance milestones, and the disbursement plan. It also identifies the team members on each side. Award recipients work on their awards in the Grants Management portal where the recipient submits deliverables and reimbursement requests.

## Grants Management hierarchy

Grants Management organizes grant data in a three-level hierarchy. This hierarchy helps you plan how to structure your agency's grant portfolio.

|Entity|Description|
|------|-----------|
|Funding program|A portfolio-level construct that represents a line of business, policy initiative, or funding authority. Funding programs are long-lived, persist across fiscal years, and define the overall budget envelope and timeline. One or more grant programs are created under a funding program.|
|Grant program|An individual funding opportunity created under a funding program. Each grant program defines eligibility criteria, budget categories, milestones, review frameworks, and the application form presented to prospective applicants on the Grants Management Portal. Each grant program creates a product model record.|
|Proposal and award|Case-level records used to receive, evaluate, and manage individual grant applications. When an applicant applies to a published grant program, they submit a proposal. If approved, the proposal transitions through the award process.Grant program managers configure performance milestones and the disbursement plan for new awards on the Award setup tab. When an award is created, it starts with the performance milestones and disbursement plan defined on the grant program's Award setup tab.|
|Award performance period|After the Grant program manager activates the award, it is published in the Grants Management portal and the applicant is notified. This starts the performance period. The award recipient can upload and submit deliverables, request reimbursements, download templates, and post in the activity stream. Award notifications appear in the portal's notifications bell icon.|

**Note:** A grant program must be linked to a funding program before it can be published. The grant program's budget and timeline must fall within the funding program's budget and timeline.

## Award management and performance period

Award management and the performance period begins when a proposal is funded and the applicant has acknowledged the result letter. Award management enables grant program managers to administer awards after acceptance, including disbursement scheduling, performance milestone tracking, and award monitoring throughout the grant lifecycle.

After the applicant accepts an award, grant program managers use the award setup tab to define performance milestones, configure disbursements, and monitor award progress. Award recipients view their award status and deliverable requirements through the Grant management Portal.

After a grant is awarded, the award management and performance period tracks the obligations attached to it. The award record carries the grant agreement, performance milestones, a disbursement plan, goals, and a team. The recipient and the grant program manager move through a shared review cycle until the award period ends.

The award record captures what the recipient committed to deliver, when funds are released, and what evidence the agency requires. Everything the agency and the recipient do during the award period happens against that record.

## What you can do with Grants Management

Grants Management supports the complete grant life cycle. Depending on your role, you can use Grants Management to:

-   Create and manage funding programs that organize grant funding under a common portfolio, line of business, or policy initiative.
-   Set up grant programs that define individual funding opportunities, including eligibility criteria, budgets, milestones, and merit review frameworks. Once a program is created, you can copy and edit it for a new grant period without starting from scratch.
-   Publish grant program announcements to the Grants Management Portal so that prospective applicants can discover and apply for funding opportunities.
-   Accept, screen, and evaluate grant proposals submitted by applicants through guided playbook workflows, including eligibility checks powered by the PaCE.
-   Create and assign merit review tasks to internal review teams, and track scoring and ranking of proposals using configurable scoring frameworks.
-   Build funding proposals that allocate budgets across selected applicants, and route award decisions to the grants program director for approval.
-   Grant program managers can propose and submit funding decisions for any scored subset of applications at any time. They don't have to wait for the entire proposal portfolio to complete review. For more information, see [Rolling grant approvals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gm-rolling-grant-approvals-concept.md).

-   Generate results letters to notify applicants of award, rejection \(ineligible\), or rejection \(decline\) outcomes, with the merit review summary where applicable.
-   Track applicant acknowledgment or decline of awarded grants.
-   Create grant awards from result notices, add the award team and the signed grant agreement, and activate the award to start its performance period.
-   Define the performance milestones and disbursement plan that a grant program's awards start with.
-   Let recipients view their awards, submit deliverables, and request reimbursements in the Grants Management Portal.
-   Review the deliverables that recipients submit for performance milestones and disbursements, and approve them or return them to the recipient.

## Related information

To get started with Grants Management, see the following topics:

-   [Install Grants Management for Public Sector Digital Services](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-install-grants-management.md)

-   [Create a funding program for Public Sector Digital Services](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-using-set-up-funding-program-dita.md)
-   [Create a grant program for Public Sector Digital Services](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-using-set-up-grants-management-program.md)
-   [Using the Grants Management Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-using-grants-mgmt-portal.md)

-   [Using the Reviewer Service Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-using-merit-review-portal-agent.md)

-   [Grant award records in the workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-using-grant-award-record.md)
-   [Award records in the Grants Management portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-award-record.md)
-   [Grants Management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-grants-state-model.md)

