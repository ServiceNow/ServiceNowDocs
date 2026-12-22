---
title: AI Risk and Compliance release notes
description: The ServiceNow AI Risk and Compliance application provides a centralized process for assessing AI assets, scoring risk, and driving remediation. Release notes are organized by version.Version 23.0 introduces updated playbooks, risk classification for unmanaged assets, and domain separation for governance assets are available in this release.Version 23.1 introduces direct business application associations for AI assets and improves Employee Center redirection to Control Tower workspace records.Version 23.4 of AI Risk and Compliance routes lifecycle onboarding tasks by persona, updates the AI risk management decision table, and adds column personalization and a compliance score API. Some AI skills are now off by default.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/grc-ai-risk-and-compliance-rn.html
release: brazil
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 12
keywords: [AI risk and compliance, AIRC, AI Risk and Compliance, AI Risk and Compliance]
breadcrumb: [Governance, Risk, and Compliance release notes, Product release notes]
---

# AI Risk and Compliance release notes

The ServiceNow® AI Risk and Compliance application provides a centralized process for assessing AI assets, scoring risk, and driving remediation. Release notes are organized by version.

## About AI Risk and Compliance

-   Assess, score, and monitor risk across your AI assets, from onboarding through deployment, until retirement.
-   Centralize regulatory risk assessments, impact assessments, issue tracking, and remediation in a single workspace.
-   Manage risk and compliance scores for AI assets throughout their life cycle with workflows for ongoing oversight and risk management.
-   Manage conformity of AI assets with global regulations and frameworks.
-   Identify and address potential impacts on privacy, non-discrimination, and other human rights.

See [September 2026](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/grc-ai-risk-and-compliance-rn.md) for more information.

**Important:** For Now LLM Service model updates for each release, see [Model provider updates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-llm-model-updates.md).

## Activation and other requirements

-   **Activation information**

    Install AI Risk and Compliance by requesting it from the ServiceNow Store. Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

    **Important:** Governance workstream activities, including impact assessments, risk assessments, control attestations, issues, policy exceptions, AI cases, and AI inquiries, aren't supported in the AI-native experience. This also applies to business configuration and administration activities, such as setting up risk assessment methodologies and assessment templates. Access and view the system of record through the workspace-based experience.

-   **Upgrade information**

    If you're upgrading from an earlier release, upgrade sequentially through each release. Upgrade scripts depend on running in order, and skipping releases can cause data inconsistencies or broken functionality.

    **Warning:** If AI Risk and Compliance, EA Workspace, and Control Tower Core are upgraded out of sync, business application associations may be lost or unavailable. For more information, see [Enterprise Architecture for AICT plugin installation and upgrade considerations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-ea-common-upgrade-considerations.md) and [Configuring AI Risk and Compliance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/configuring-ai-risk-and-compliance.md).

-   **Activating skills, agents, and workflows**

    Starting with the December 2026 release, many AI assets \(generative AI skills, AI agents, agentic workflows, and AI specialists\) will be OFF by default. If you're actively using AI assets, those will remain ON after the upgrade. To turn on generative AI skills use the [AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-a-now-assist-skill.md). To turn on AI agents, agentic workflows, or AI specialists, use [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aias-landing.md).


**Note:** AI Risk and Compliance is available in the ServiceNow Store. For details, see the "Activation information" section of these release notes.

**Parent Topic:**[Governance, Risk, and Compliance release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/grc-rn-landing.md)

## September 2026

Version 23.0 introduces updated playbooks, risk classification for unmanaged assets, and domain separation for governance assets are available in this release.

### What's new

-   ****

    After upgrading to version 23.0.3, manage AI assets through structured life cycle workflows using the updated playbooks in Control Tower. These playbooks automate governance tasks, route approvals, and track compliance requirements across onboarding, maintenance, and retirement phases. Use the **Review and switch** button to review the effect on your existing playbooks, flows, and subflows before switching to the new playbook.

-   **[AI reviewer assist for risk assessments](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/ai-based-reviewer-assistant-for-assessments.md)**

    After upgrading to version 23.0.2, AI Risk and Compliance analysts reviewing assessments can review AI-assisted recommendations and assign relevant control objectives and risk statements from the compliance library. The Control Objective Recommender and Risk Statement Recommender skills generate the recommendations. The skills analyze the completed assessment responses and display relevant control objectives and risk statements from the Risk and Compliance library. Accepted recommendations apply automatically to the AI asset.


### What's changed

-   **[Domain separation and Super Intelligence Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-domain-separation.md)**

    Domain separation is supported for Control Tower. Domain separation enables separation of data, processes, and administrative tasks into logical groupings called domains. Administrators can control several aspects of this separation, including which users can see and access data. For AI Risk and Compliance, domain separation isolates each domain's risk posture while letting administrators at a parent domain see and manage risk across their child domains.

-   **[Reviewing regulatory classification and compliance status](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/gov-airc-regulatory-status.md) for unmanaged AI systems**

    After upgrading to version 23.0.3, unmanaged AI systems receive a risk classification and appear on the Regulatory risk classification donut chart. The risk classification is calculated from the **Use and purpose** fields completed when the asset is created. After the asset moves to the **Managed** state, the risk classification is revised based on updates to the **Use and purpose** fields or based on regulatory risk classification updates.

-   **[Continuous controls monitoring in the AI Risk and Compliance Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/airc-continuous-controls-monitoring.md)**

    After upgrading to version 23.0.3, the **Save** button in the Compliance evaluation enables AI Risk and Compliance Analyst \[sn\_grc\_ai\_gov.ai\_risk\_and\_compliance\_analyst\] to maintain the configuration changes in **Draft** state before publishing. A dedicated **Owner** field lets you specify the owner of individual compliance evaluation configurations and displays the owner name in a column. Assigning ownership adds accountability and shows users who configured the rule.


## October 2026

Version 23.1 introduces direct business application associations for AI assets and improves Employee Center redirection to Control Tower workspace records.

### What's new

-   **[Direct business application associations for AI systems](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/request-ai-system-form.md)**

    Business applications can be mapped directly to AI system records during intake, without requiring Enterprise Architecture Workspace to be installed. After upgrading Control Tower to version 9.0.3 and AI Risk and Compliance to version 23.1.1, Enterprise Architecture for AICT \(com.sn\_ea\_aict\) decouples the AI system-to-business-application association from Enterprise Architecture Workspace. The plugin installs automatically with Control Tower Core at the required version.

    **Warning:** If AI Risk and Compliance, EA Workspace, and Control Tower Core are upgraded out of sync, business application associations may be lost or unavailable. For more information, see [Enterprise Architecture for AICT plugin installation and upgrade considerations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-ea-common-upgrade-considerations.md), [Enterprise Architecture for AICT plugin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-portfolio-management/eaw-aict.md), and [Configuring AI Risk and Compliance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/configuring-ai-risk-and-compliance.md).


### What's changed

-   **Links to Control Tower updated for Employee Center submissions**

    After upgrading AI Risk and Compliance to version 23.1.1, for AI use case, AI model, and dataset submissions in Employee Center, the **here** link in the confirmation message and the **Open in AI Control Tower** link on the post-submission page now open the corresponding record in Control Tower instead of the legacy Control Tower workspace. You still land on the Employee Center governance-details page immediately after submitting; only the destination of these links changed.

    The Employee Center AI asset list view's redirection link was also updated to open the Control Tower inventory.

    The AI system, AI model, and dataset record headers also display the corresponding record name and identifier after submission.

    **Note:** AI case and AI inquiry submissions in Employee Center aren't affected by this change.


## December 2026

Version 23.4 of AI Risk and Compliance routes lifecycle onboarding tasks by persona, updates the AI risk management decision table, and adds column personalization and a compliance score API. Some AI skills are now off by default.

### What's new

-   **[Lifecycle onboarding playbook version 2.1: configure risk tasks in the decision table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-configuring-playbooks.md)**

    You can now configure the AI risk and compliance tasks of the AI asset onboarding playbook using the AI risk management decision table, without copying or editing flows. Each row of the table creates one task when its conditions match, and sets the title, description, due date, priority, responsible team, assignee, reviewer, and assessment template of the task. To change a default task, edit its row. To add a task, add a row. Every row that matches a phase creates its own task, so a phase can have several tasks of the same type. The update includes:

    -   Assess: Opening an impact, risk, conformity, or control attestation task takes each persona to the page they work on. If you have the AI Risk and Compliance analyst role \[sn\_grc\_ai\_gov.ai\_risk\_and\_compliance\_analyst\], you can use **View assessment** on tasks that are closed incomplete or canceled.
    -   Build and Test: The Create control attestation task is a decision table row with its own description, priority, and due date. Conformity assessment tasks open the right page for each persona.
    -   Assessments from templates: When a row names an assessment template, the playbook creates an AI assessment from that template and links the task to it. The assessment is assigned to the row's task assignee, or to the AI system's business owner if the row doesn't set one.
    -   Status messages: Playbook status errors name the task, the AI asset, the phase, and the request, and the assessment template when one is missing, so that you can find the cause.
    -   Restart: If you have the AI steward role \[sn\_ai\_governance.ai\_steward\], you can restart the onboarding playbook from the **Lifecycle** tab of an AI asset, for open onboarding requests on version 2 of the playbook. You enter a reason, and the playbook restarts from the Assess phase without creating a duplicate Deploy asset task.
    -   Descriptions: The default tasks \(impact assessment, risk assessment, create control attestation, and conformity assessment\) include a description of the task's purpose, steps, and what happens next. You can change the descriptions in the decision table.
-   **Personalize columns on the Risk &amp; compliance tab of an AI asset record**

    You can personalize the columns of the related lists on the **Risk &amp; compliance** tab of an AI asset record. The **Risks** and **Bulk risk assessments** lists also show updated default columns.

-   **Compliance score API for AI assets**

    If you have the AI Risk and Compliance reader role \[sn\_grc\_ai\_gov.ai\_risk\_and\_compliance\_reader\] or the Business User role \[sn\_grc\_ai\_gov.ai\_risk\_and\_compliance\_business\_user\], you can call a new API that returns the compliance score for your AI assets. To compare the current score with an earlier score, send a GET request to /api/sn\_grc\_ai\_gov/aiuxriskcompliancereport/compliance-score with the **days** parameter set to a whole number from 1 to 365. To get the score of one governed AI asset, add the **assetId** parameter. Without it, you get the average score across the active AI systems in the inventory. Scores are whole numbers. If no score data exists, the current score, the previous score, and the change are `null`, not 0.


### What's changed

-   **AI risk management decision table updated**

    The decision table has these changes:

    -   If you have the AICT admin role \[sn\_ai\_governance.workspace\_admin\], you can edit and publish the table from **Settings** &gt; **Playbooks** &gt; **Decision tables**. Previously the table was read-only.
    -   The table adds result columns: **Title**, **Description**, **Due in \(days\)**, **Priority**, **Assessment template**, **Responsible team**, **Task assignee**, **Task reviewer**, **Task assignee \(dynamic\)**, and **Task reviewer \(dynamic\)**. The **Check duplicate** column is renamed **Duplicate check**. Each column description says what it controls.
    -   A specific user in **Task assignee** or **Task reviewer** takes precedence over the dynamic columns, which pick the AI asset business owner, the AI asset analyst, or the AI asset approval request assignee.
    -   A title can include `{asset_name}`, which is replaced with the name of the AI asset. A title longer than 160 characters is truncated to 160 characters.
    -   Risk assessment tasks take their title, description, priority, and due date from the row. Their assignee and reviewer are the AI asset analyst, whatever the row says.
    -   The assessment, or the AI asset task, linked to an approval task is assigned to the approval task's assignee, and gets the row's title, description, priority, and due date.
-   **Role, access, and interface changes**
    -   The Business User role \[sn\_grc\_ai\_gov.ai\_risk\_and\_compliance\_business\_user\] now includes the `ara_assessor` role. If you have the Business User role, you can complete assigned object-based risk assessment tasks for risks rated High or higher without a separate assessor role.
    -   The analyst view of the Home page is removed. All users see one Home page, and the cards shown depend on the user's role.
    -   The **Risk &amp; compliance** tab is hidden on unmanaged assets and MCP servers.
    -   On the Employee Center card for AI assets, **Lifecycle phase** is shown only when your entitlements include AI Control Tower. Check your entitlements to determine whether you have access to this field.
    -   If you have the AI asset owner role \[sn\_ai\_asset\_mgmt.ai\_asset\_owner\] or the Product owner role, you can open the Risk assessments and Regulatory risk assessments lists on the **Risk &amp; compliance** tab of an AI asset record in Control Tower.
    -   If you have the Lite Operator role \[`sn_compliance.control_framework_business_user`\], you can view your own attestations on the **Attestations** related list of an AI asset task. The list appears when the task is in the Assigned, Work in progress, Review, or Closed complete state.
    -   Unsupervised AI insight actions display **Automate with AI**. Supervised actions display **Review with Otto** when the conversational experience is available. If it isn't, they display **View details**.
    -   You can no longer enter a past due date on an AI asset change request, offboarding request, or approval task. Enter today's date or a future date. If you have the AI asset owner role \[sn\_ai\_asset\_mgmt.ai\_asset\_owner\], this applies to the due date that you set on a change request or offboarding request. If you have the AI steward role \[sn\_ai\_governance.ai\_steward\], it applies to the due date that you set on an approval task.
-   **Customized version 1 flows flagged during opt-in**

    After you upgrade AI Asset Management to version 6.4.3, when you opt in to version 2 of the onboarding playbook, the opt-in wizard lists the version 1 flows that you customized or copied. These flows stay active after you switch. In Workflow Studio, review them and deactivate any that overlap with the new playbook. If any shipped version 1 flow is customized, the upgrade doesn't opt you in automatically.

-   **Compliance evaluations compare percentage thresholds to a 0 to 100 score**

    Compliance evaluations now compare percentage thresholds against the 0 to 100 score instead of the provider's 0 to 1 value. After you upgrade, the next evaluation run can return a different result for existing evaluations. Review your percentage thresholds.

-   **AI asset owners can view the AI asset inventory**

    After you upgrade AI Asset Management to version 6.4.3, the AI asset owner role \[sn\_ai\_asset\_mgmt.ai\_asset\_owner\] contains the sn\_ai\_governance.aict\_inventory\_viewer role, which gives view access to AI asset inventory. If you have the AI asset owner role, you can view the inventory without requesting extra access.

-   **AI skills in AI Risk and Compliance off by default**

    Starting with the December 2026 release, many AI assets \(generative AI skills, AI agents, agentic workflows, and AI specialists\) will be OFF by default. If you're actively using AI assets, those will remain ON after the upgrade. To turn on generative AI skills use the [AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configure-a-now-assist-skill.md). To turn on AI agents, agentic workflows, or AI specialists, use [AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aias-landing.md).


