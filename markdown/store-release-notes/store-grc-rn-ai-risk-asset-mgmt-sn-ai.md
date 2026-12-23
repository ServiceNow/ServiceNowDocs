---
title: AI Risk and Asset Management for ServiceNow AI release notes
description: Version history for the ServiceNow AI Risk and Asset Management for ServiceNow AI application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-grc-rn-ai-risk-asset-mgmt-sn-ai.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 6
breadcrumb: [ServiceNow Store - Governance, Risk, and Compliance version history release notes, ServiceNow Store version history release notes]
---

# AI Risk and Asset Management for ServiceNow AI release notes

Version history for the ServiceNow® AI Risk and Asset Management for ServiceNow® AI application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 1.8.3 - December 2026 \(Brazil\)**
    -   New:
        -   Persona-based routing for assessment tasks: Impact, risk and conformity assessment tasks open the appropriate page based on the user's persona in the Control Tower 1.0 workspace, Control Tower 2.0 Activity Center and the AI asset onboarding playbook.
        -   Assessment approval task field locking: Impact, risk and conformity approval tasks now lock the Assigned to, Due date and Priority fields in Control Tower 1.0 and 2.0.
        -   Ready-for-deployment task actions by persona.
        -   Control attestation task visibility for Control Tower 2.0: Control attestation tasks now show their attestation checklist across the task's full lifecycle, not just during review.
        -   Configurable AI risk management decision table: Users with the AICT admin role can now edit the shipped decision table directly to set which risk tasks the onboarding playbook creates. Previously it was read-only.
        -   Restart the onboarding playbook: AI Stewards can now restart the AI asset onboarding playbook using a new "Restart playbook" option on the AIUX lifecycle page.
        -   Control Tower 2.0 asset record revamp: Missing governance detail fields have been added.
    -   Fixed:
        -   Playbook status errors are now dynamic and state the cause.
        -   Risk "Remove" button. The confirmation message was clarified: Removing a risk or control unlinks it from the AI asset and changes its status to Retired. The confirmation now says so.
        -   IRM standalone: Playbook Phase and Playbook Status are hidden. Related Entity now maps correctly in the AIRC workspace. The Risk &amp; Compliance tab is hidden on Unmanaged AI asset record pages.
        -   Risk management subflow and decision table: The subflow no longer creates duplicate risk tasks on re-run. Tasks now follow the decision table's fields, and edits to the table show consistently in the AIRC workspace.
        -   Assessments: Impact, risk and bulk assessments now handle scope, assignees, approvers, overdue dates and risk classification correctly. Duplicate Smart Assessments are no longer created, and questionnaires now close properly.
        -   Lifecycle and configuration: Lifecycle tasks and reject requests now behave consistently. CI checks, RAM validation and CCM scoring now work as expected, and Foundation-only customers can see the risk statement skills.
        -   UI, accessibility and localization: Record visibility is now consistent across Control Tower 1.0 and 2.0. Buttons have accessible names, and translation and truncation issues are resolved.
        -   All the AI skills and agents are shipped inactive by default.
-   **Version 1.7.1 - November 2026 \(Brazil\)**
    -   Fixed:
        -   Playbook and lifecycle experiences, including query conditions on the lifecycle tab and decision-table lists, were not working as expected.
        -   Rejection comments now display correctly on AI Systems when an asset is rejected.
        -   Status updates during asset rejection are now consistent—rejected change and offboarding requests are automatically set to the 'Cancelled' state.
-   **Version 1.6.2 - October 2026 \(Brazil\)**
    -   New:
        -   Implemented EA integration with AI Asset intake process. Business application can be mapped to Asset record.
        -   Implemented new AI Data Marketplace integration to enable business owners to publish asset to AI &amp; Data marketplace portal.
    -   Fixed:
        -   Bulk risk assessment creation issue.
        -   Entity owner default user issue.
        -   Implemented changes to enable improved security.
-   **Version 1.5.3 - September 2026 \(Brazil\)**
    -   New:
        -   Enhanced AI Control Tower to automatically classify AI systems by risk at onboarding, helping identify managed and unmanaged assets and reducing manual review effort.
        -   Improved user experience and ability to save &amp; continue Evaluation configurations for continuous monitoring of AI assets.
        -   Enhanced AI Control Tower to support domain-separation readiness, enabling assessment and planning for client-level data segregation and multi-tenant deployments.
        -   Introduced new onboarding Playbook with dynamic &amp; risk-based execution &amp; lifecycle task management.
        -   Introduced new AI capabilities to recommend control objectives and risk statements on AI impact assessment task.
-   **Version 1.4.2 - August 2026 \(Australia\)**
    -   New:
        -   Product Owner Persona \(Risk-based Tasks\)AI product owners can now access and act on risk and compliance lifecycle tasks, such as impact assessments and control attestations, from the Task Inbox and Activity Center in AI Control Tower. The Activity Center surfaces AI asset tasks, issues, policy exceptions, and AI cases for this persona. On the asset record page, the Risk and Compliance tab now shows only the Governance widget for product owners; risk assessments and regulatory risk assessments are hidden from the Assessments section, matching the scope of tasks this persona is responsible for.
        -   Continuous Controls Monitoring Continuous Controls Monitoring automates and accelerate control verification, reducing manual testing burden and providing real-time visibility into control health. Configure indicators that run on a schedule to evaluate whether a control is compliant or non-compliant. When an indicator fails, an issue is created so that the product owner of the affected asset can remediate it.
    -   Changed: As part of MRA Security Enhancements, Strengthened authorization validation within Multiple Record Association \(MRA\) workflows to improve security and ensure access checks are consistently enforced during record association operations
-   **Version 1.1.4 - August 2026 \(Zurich\)**
    -   New:
        -   Product Owner Persona \(Risk-based Tasks\)AI product owners can now access and act on risk and compliance lifecycle tasks, such as impact assessments and control attestations, from the Task Inbox and Activity Center in AI Control Tower. The Activity Center surfaces AI asset tasks, issues, policy exceptions, and AI cases for this persona. On the asset record page, the Risk and Compliance tab now shows only the Governance widget for product owners; risk assessments and regulatory risk assessments are hidden from the Assessments section, matching the scope of tasks this persona is responsible for.
        -   Continuous Controls MonitoringContinuous Controls Monitoring automates and accelerate control verification, reducing manual testing burden and providing real-time visibility into control health. Configure indicators that run on a schedule to evaluate whether a control is compliant or non-compliant. When an indicator fails, an issue is created so that the product owner of the affected asset can remediate it.
    -   Changed: As part of MRA Security Enhancements, Strengthened authorization validation within Multiple Record Association \(MRA\) workflows to improve security and ensure access checks are consistently enforced during record association operations
-   **Version 1.3.1 - July 2026 \(Australia\)**
    -   New:
        -   Create and document governance, risk, and compliance issues with guided assistance from the employee center.
        -   Generate concise summaries of complex GRC issues for faster review and decision-making.
        -   Create executive summaries of risk assessments to communicate findings to stakeholders.
        -   Generate responses to assessment questions based on past assessments and reference documentation.
        -   Identify related control objectives from your controls library to reduce duplication.
-   **Version 1.2.0 - June 2026 \(Australia\)**
    -   New:
        -   Manage Smart Assessment  templates with versioning support. Create, publish, and delete template versions to support consistent assessment governance.
        -   View the entity, risk, and control for each assessment directly in task and work queue lists, without opening individual records.
        -   Access authority documents, agency mappings, and citations for additional AI regulatory frameworks in the AI Risk and Compliance content pack.
    -   Changed: Added automated impact assessment flow whenever an AI Dataset is created.
    -   Fixed:
        -   Localization &amp; Performance issues are fixed.
        -   Fixed issue w.r.t to retired controls. Retired controls are excluded from the control based widgets.
        -   Fixed issue related to synchronization of AI asset life cycle tasks between AI Risk and Compliance and AICT workspace.
        -   Fixed functional domain issue w.r.t indicators feature on AI asset record page.
-   **Version 1.1.0 - May 2026 \(Australia\)**

    Fixed: Resolved an issue in the existing workflow automation for lifecycle tasks.

-   **Version 1.0.1 - April 2026**

    This application packages AI Risk Management and AI Asset management features of AICT product.


**Parent Topic:**[ServiceNow Store - Governance, Risk, and Compliance version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-rn-grc.md)

