---
title: Grants Management release notes
description: Version history for the Grants Management application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-integrationhub-rn-grants-mgmt-playbook.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 3
breadcrumb: [ServiceNow Store - Public Sector Industry version history release notes, ServiceNow Store version history release notes]
---

# Grants Management release notes

Version history for the Grants Management application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 2.0.1 - December 2026**
    -   New:
        -   Grant Award Record Workspace View enables comprehensive award lifecycle management. Grants Program Managers can now create, update, and track award records in the Workspace, including metadata, milestones, goals, team, budget, disbursements, agreements, and change requests. The system supports both automatic and manual award creation, real-time progress tracking, and structured visibility into award components.
        -   Configurable Disbursement Planning for awards. Agencies can now define disbursement plans per award, select disbursement types and frequencies, allocate funds, and link disbursement tasks to milestones or deliverables. The module enforces allocation validation and supports safe regeneration of schedules.
        -   Performance Milestone Configuration with reviewer assignment and resubmission logic. Agencies can configure milestones with categories, assign reviewers, manage deliverables, and enable resubmission workflows. Milestones are bulk-configured at the program level and instantiated per award.
        -   Portal Award Record view for applicants. Awardees can now view all relevant award information in the portal, including award details, budget, team contacts, requests, goals, agreements, activity updates, milestones, deliverables, and disbursements.
        -   Reclaim funds when applicant declines or does not respond to award letter. The system now reclaims funds for proposals declined or not responded to, updating proposal state and funding allocation accordingly.
    -   Fixed:
        -   GSM Business Profile fields for proposals and awards now ship only when the Grants Management plugin is enabled.
        -   Program Budget form component and fix script have resolved existing issues with program budgets.
        -   Grant program Playbook view no longer switches back to the Details view when clicking through stages.
-   **Version 1.42.1 - September 2026**

    Bug fixes.

-   **Version 1.41.0 - July 2026**
    -   This release introduces flexibility in how you manage program budgets and review documents, along with other enhancements.
    -   Changed:
        -   Configurable program stepper: The Program Lifecycle Stepper can now be turned on or off per instance, giving you control over how the program journey is displayed. It's off by default.
        -   More flexible program budgets: You can now set up programs with multiple awards and variable payout amounts, and choose how funding is allocated across awards \(single award, multiple equal awards, or multiple variable awards\). Budget changes now flow through automatically to award totals, funding records, and validation.
        -   Easier document review: Reviewers can now request a corrected document directly, with the related task created automatically. If a document is flagged by mistake, a new "Undo" option sends it back for verification, making corrections quicker and less error-prone.
    -   Fixed: Bug fixes
-   **Version 1.31.1 - June 2026**
    -   Rolling grant application submissions and approvals let you submit funding or decline recommendations for any scored proposal subset, enabling incremental funding decisions without waiting for the entire proposal portfolio to complete review.
    -   Release result letters per proposal for rolling grant approval scenarios in Grants Management.
    -   Defect fixes
-   **Version 1.22.0 - May 2026**
    -   Defect fixes
    -   Updated missing translations for UI text
-   **Version 1.21.5 - April 2026**

    Defect fixes for localization, functional, and accessibility issues.

-   **Version 1.21.0 - February 2026**
    -   V1 Enhancements
        -   Applicant Experience Enhancements
        -   Program Manager Productivity
        -   Merit Review &amp; Scoring Improvements
        -   Flexible Funding Workflows
        -   Document Management Enhancements
        -   UI and System Updates
    -   Funding Programs: New top‑level container to align grants to legislated initiatives, centralize budgets, and report across multiple programs
-   **Version 1.2.0 - August 2025**
    -   Reviewer Service Portal: A dedicated interface for reviewers to score, track, and manage applications.
    -   Grants Management Portal &gt; Results Tab: Applicants can now view and download decision letters and merit summaries, and accept or decline awards directly in the portal.
    -   Playbooks: Visual, step-by-step setup guidance for Grant Program Managers.
        -   New Phases Added:
            -   Evaluate: Conduct merit review activities and build funding proposals.
            -   Decision: Communicate decisions using result letter templates, including merit review summaries and decision reasons.
        -   New Activities in Setup Playbook:
            -   Choosing reviewer groups.
            -   Selecting result letter templates.
-   **Version 1.0.6 - August 2025**

    Fixed: Coral Theme Uptake Fixes for Custom Activity UIs.

-   **Version 1.0.2 - May 2025**

    The Public Sector Digital Services \(PSDS\) Grants Management Playbook enables government agencies to simplify and streamline grant program set-up, management, application intake, and screening. This application helps alleviate many of the systemic challenges government grant programs face today, including outdated grant-making systems, data fragmentation, workflow bottlenecks, and end-to-end visibility.


