---
title: Using Grants Management
description: Use Grants Management for Public Sector Digital Services to set up and award grants, and screen proposals for them​.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-using-grants-management-playbook.html
release: brazil
topic_type: concept
last_updated: "2025-07-31"
reading_time_minutes: 13
keywords: [Using grants management, setup grants, configure grants]
breadcrumb: [Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Using Grants Management

Use Grants Management for Public Sector Digital Services to set up and award grants, and screen proposals for them​.

Grants are financial funding provided to individuals or organizations for a particular purpose, usually to fund initiatives that serve the public good. The Public Sector Digital Services \(PSDS\) Grants Management Playbook provides a structured process for managing grant applications. It begins with application intake, where applicants submit required forms and eligibility is verified. The review and evaluation phase involves initial screening, technical assessments, and scoring to determine funding recommendations. Once selections are made, agencies proceed with award decisions and notifications, followed by grant agreement execution, where terms, and reporting requirements are established.

The Grants Management playbooks cover the pre-award phase, from program setup and application intake to the award decision. After the applicant acknowledges the result letter, the grant program manager creates an award and manages it through its performance period.

## Grants Management landing page

The Grants Management experience begins on the Grants Management landing page for grants agents and grants program managers. Grants organizations may customize their landing pages with branding colors or other display changes, but the components may remain the same.

The following is an example of how the default landing page appears in the Public Sector Workspace Grants Management workspace for a grant agents or grant program manager.

\[Omitted image "psds\_gmp\_landing\_page.png"\] Alt text: grants management landing page view for agents or managers

Here, you can see your workload at a glance, showing active cases, shared cases, upcoming deadlines and events, recent activity, and pending tasks. You can customize this view to your preferences, sorting cases and tasks with custom filters. You can create a grant program directly from this view, or you can navigate to the Lists menu to create it from there.

## Grants Management Program Setup Playbook

This is the first step in creating a grant program for applicants to submit to.

The process begins with program definition, where agencies establish milestones, internal program team members, eligibility criteria, budgets, and key performance metrics. Next, agencies configure the application process, defining required forms, terms and conditions, required budget categories, and review teams. Once the grant program is configured, it is reviewed, approved, and then published.

\[Omitted image "psds\_gmp\_program\_setup\_playbook\_initial\_view.png"\] Alt text: grants management playbook setup initial view for agents or managers

This playbook contains four stages, and several activities in each stage. It guides the program manager through the process of creating a grants program. The process includes defining key details, creating the announcement, defining budget and milestones, defining eligibility, and publishing it to the agency's Grants Management Portal. For more information on using the PSP to create a GP, see [Using the Grant Program Setup Playbook in Grants Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-pgr-setup.md).

Once you create a Grant program and publish it using the Program Setup Playbook, you can view the details on the program information record page.

## Grants Management Program Record page

After grant program set-up is complete, you can see the program details organized into a single grant program record, using the Details, Award setup, Budget, Teams, Milestones, Proposals, Merit Reviews, Funding Allocation, and Result Notices tabs. This view is available even before you publish the opportunity to the portal for applicants to submit. After you publish the opportunity, the state displays as **Accepting Proposals** in this view. You can see all active proposals for the grant program by selecting the **Proposal** tab, and edit some program details by selecting the corresponding tabs.

\[Omitted image "psds\_gmp-case-view-workspace.png"\] Alt text: case record view for agent

For grants managers and agents, the grants program information record page aims to be a one-stop shop. For more information on configuring the page collection, see [Configure grants program record tabs in Grants Proposal Playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-gpp-tabs.md)

## Grant Program Record Page tabs

Grants managers and directors will mainly interact with case details through the dedicated program information tabs in the workspace.

\[Omitted image "psds-gmp-award-management-tabs.png"\] Alt text: grants program record tabs

-   **Details**

    The **Details** tab displays the grant program record in read-only mode. The program start and end dates remain editable.

-   **Award setup**

    Use the **Award setup** tab to define performance milestones and the disbursement plan for the award performance period.

-   **Budget**

    Use the **Budget** tab to enter award and budget information, communicate the financial scope of the grant program, and help internal teams and applicants understand potential funding amounts. Awards can be given in two ways:

    -   Single award: the award amount equals the total of the award categories.
    -   Multiple awards: specify the target number of awards and the maximum budget per award.
-   **Teams**

    The **Teams** tab enables the Grants Program Manager to view, manage, and maintain team roles assigned to the proposal. Roles include internal teams, points of contact \(POCs\), and review teams. Use this tab to track access and responsibilities throughout the grant lifecycle.

-   **Milestones**

    The **Milestones** tab shows the program's milestones on a timeline that spans the program start and end dates. Each milestone card shows the name, due date, type, and state. Users can add a milestone, edit it, or delete it. Deleting asks for confirmation, and leaving a milestone with unsaved changes prompts the user first.

-   **Proposals**

    The **Proposals** tab lists every proposal that applicants submitted to the grant program. The list shows the proposal number, state, short description, applicant type, and submission date. Users can open a proposal from the list.

-   **Merit Reviews**

    The **Merit Reviews** tab allows grants program manager to view all merit review tasks associated with the program. It lists the merit review tasks for proposals under the program. The list shows the task number, assignment group, assigned to, state, escalation, score, time remaining, and last updated date. The grants program manager can Reset state \(after a confirmation\) and Release tasks. Release is blocked until every task has a reviewer, and a reviewer group must be chosen before a reviewer.

-   **Funding Proposals**

    The **Funding Proposals** tab provides a list of proposals that have successfully gone through merit review and now require the next decision step. It is intended for the Grant Program Manager and Grant Program Director, who are responsible for recommending proposals for funding or marking them as declined.

    Starting with Grants management version 1.31, you can process funding decisions incrementally as proposals are scored. Use the Rolling grant approval feature, or continue working in the traditional full-portfolio model. The Rolling grant approval feature lets you propose awards and declines for any scored subset of applications at any time. Decisions don't require the entire proposal portfolio to complete review.

-   **Funding Allocation**

    The **Funding Allocation** tab is where the Grant Program Manager decides how the program budget is distributed across scored proposals. A Funding requests list shows the scored proposals that are awaiting a decision. For each proposal the user enters a recommended budget and a decision reason with a funding justification, or marks the proposal for decline. The tab includes charts that show the spending overview, a stacked bar of the budget breakdown, and the decisions still in progress. The user then sends the funding allocation for approval, with an optional comment, and the approver can approve or decline it. The tab checks that allocated proposal budgets don't exceed the Total award budget allocated value.

-   **Result Notices**

    The **Results Notices** tab displays all Result Letter tasks for the open grant program. When all tasks are ready, the Grants Program Manager can release the results to all applicants at once. This coordinated release confirms that applicants receive results at the same time and that no applicant is notified before all decisions are finalized.

-   **Awards**

    Starting with Grants management version 2.0.1, the **Awards** tab lists the awards made under the grant program. The list stays empty until the grant program manager creates awards from the **Results** notices tab.


You can control what tabs are displayed in the Grant Program Record Page Collection, or adjust the order of the tabs. For more information on customizing the tabs that are displayed on the record page, see [Configure grants program record tabs in Grants Proposal Playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-gpp-tabs.md).

## Grants Management Application Intake​

For applicants, the application intake experience happens entirely on the Grants Management Portal, separate from the grants program manager/agent view. This feature improves self-service with a Grants Management Portal that simplifies finding, applying for, and tracking grants. Reduce applicant effort with guided intake, including save, resume, and export functionality​. Increase agent productivity with tools to make screening submissions easy​. This is where applicants will submit proposals for a grant program that was published by a grants program manager using the setup step. They can then be screened in the agent portion of the intake and screening feature. With a guided intake setup, including save, resume, and export functionality, Grants Management Intake aims to simplify the process of finding, applying for, and tracking grants for applicants.

\[Omitted image "psds-gmp-applicant-view.png"\] Alt text: entity record view

An applicant submitting a proposal is the first stage of the grants proposal playbook. The playbook is in the screen stage by the time it arrives to the agent. An agent cannot submit an application on behalf of an agent.

For more information on how applicants can use the Grants Management to view grants opportunities, submit applications, and view results, see [Using the Grants Management Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-using-grants-mgmt-portal.md).

## Grants Management Application Screening

The application screening feature gives grants program managers \(case agents\) and directors visibility across all proposal and submission details for a grant program. After an applicant submits a proposal, agents can use screening tools to streamline their review. The Grants Proposal Workflow in Public Sector Digital Services Grants Management provides a structured process for managing grant proposals through the pre-award phase.

Using the Grants Management Screening feature, managers can:

-   Review the proposal
-   Confirm eligibility
-   Approve new contacts
-   Verifying documents submitted by the applicants

\[Omitted image "psds-gmp-rev-prop-details.png"\] Alt text: Enter Applicant information view

For more information on how grants managers can use the Application Screening feature, and [Screen a grant proposal in the Grants Proposal Playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-proposal-screen.md).

## Grants Management Application Evaluation

Grant proposals that pass the screening stage enter the evaluation phase. The grants program manager creates and assigns proposal evaluation tasks to a group of external evaluators known as merit reviewers. After all evaluation tasks are completed, the application is ready for the funding proposal phase, where grant applications are selected for approval.

\[Omitted image "psds\_gmp\_proposal-playbook\_evaluation\_view.png"\] Alt text: GM evaluation agent view

The funding proposal workflow involves the assessment of the evaluations conducted by the merit reviewers, and the definition of a proposal which will be sent to the Grant Program Director \(GPD\) for final approval. The funding proposal contains the individual grant applications which the grants program manager has selected for approval, and the proposed award amount for each.

**Note:** A grants program director can only approve or decline the entire funding proposal, not the individual grant proposals \(applications\) contained within it. A decline involves the creation of a new funding proposal which must be submitted again for approval.

## Grants Management Merit Review

For external reviewers, the Merit Review experience happens on the reviewer service portal, separate from the grants program manager/agent view. This allows external reviewers to review and score proposals, all within a dedicated portal.

\[Omitted image "psds-rsp-mrev-case-details-view.png"\] Alt text: reviewer portal grant program review task record view

For more information on using the Reviewer Service Portal as an external merit reviewer, see [Using the Reviewer Service Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-using-merit-review-portal-agent.md).

## Grants Management Application Decision

The final stage of the workflow is the decision phase. Based on the funding decisions made by the Grant Program Management team, a corresponding result letter is generated for each application. When all result letters across all applications are prepared, they are released, and the process awaits the acceptance of the outcome by the respective applicants. Applicants can access the results letter on the portal and either acknowledge or decline the award. Grant program managers can then capture the outcome of the proposal and close the record.

When the applicant acknowledges the result letter, the grant program manager creates an award from the result notice. If the applicant declines or doesn’t respond, the proposal’s funding status is set to **Funding reclaimed** and its allocated budget returns to the program’s remaining budget.

## Grants Management Award Management

Starting with Grants management version 2.0.1, the grant program manager creates an award from each result notice whose applicant acknowledged the result letter. The award starts in Draft. The grant program manager completes the award details, adds the team and the signed grant agreement when the program requires one, and sets the disbursement plan.

Activating the award starts its performance period. The awardee then submits deliverables for each performance milestone and disbursement in the Grants Management portal. The grant program manager reviews each submission and completes, returns, approves, or rejects it, and records the disbursal after the agency pays the funds.

The grant program manager can cancel an award in Draft, and can cancel or close a milestone or disbursement that the awardee can’t complete. For overdue records, the grant program manager can give the awardee more time, return the record, or close it.

The Grant Awards item in the navigation panel lists the awards the grant program manager works on. For the states of each record, see [Grants Management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-grants-state-model.md) and [Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md). For notifications, see Award management notifications.

**Related topics**  


[Create grant awards from result notices](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-create-grant-award.md)

[Grant award records in the workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-using-grant-award-record.md)

[Activate a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-activate-grant-award.md)

[Review a submitted performance milestone](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-review-award-milestone.md)

[Review a submitted disbursement](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-review-award-disbursement.md)

[Approve a disbursement and set the Approved Amount](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-approve-disbursement.md)

[Cancel a grant award and reclaim its funds](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-cancel-grant-award.md)

