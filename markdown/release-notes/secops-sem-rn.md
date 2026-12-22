---
title: Unified Security Exposure Management \(USEM\) release notes
description: The ServiceNow Unified Security Exposure Management \(USEM\) \(USEM\) application enhances exposure management with role-based views, enabling faster decision-making, efficient task handling, and streamlined approvals. See the following sections for release notes by release.This release adds priority ratings with prioritization rules, lets you recalculate remediation target dates when a finding is reassigned to a different assignment group, adds Qualys Host Detection V2 integrations that use the Qualys Host List Detection API, changes how assignment groups are updated on findings and remediation tasks, and disables support for few scanner capabilities when the unified exposure pipeline is configured.The ServiceNow Unified Security Exposure Management \(USEM\) application enhances exposure management with role-based views, enabling faster decision-making, efficient task handling, and streamlined approvals. It centralizes workflows, improves visibility across exposures, and enforces governance through configurable rules. With consistent navigation and integrated configuration, USEM boosts productivity, collaboration, and control across security operations, delivering a unified experience for exposures across assets. USEM was enhanced and updated in the Brazil release.This release adds a Change Request approval path to scheduled patch deployments, and separates risk modification from exception requests.This release rolls up SSVC decision values from CVEs to third-party entries, automatically re-evaluates remediation tasks when a finding's preferred solution changes, and adds support for deploying multiple patches in a single Microsoft SCCM or HCL BigFix deployment.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/secops-sem-rn.html
release: brazil
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 12
keywords: [usem release notes, Unified Security Exposure Management, USEM, Unified Security Exposure Management, USEM, Patch Orchestration, Risk modification, Exception Management, Unified Security Exposure Management, USEM, SSVC, Patch Orchestration]
breadcrumb: [Security Operations release notes, Product release notes]
---

# Unified Security Exposure Management \(USEM\) release notes

The ServiceNow® Unified Security Exposure Management \(USEM\) \(USEM\) application enhances exposure management with role-based views, enabling faster decision-making, efficient task handling, and streamlined approvals. See the following sections for release notes by release.

## About Unified Security Exposure Management \(USEM\)

-   Centralize exposure management workflows, improve visibility across exposures, and enforce governance through configurable rules.
-   Reduce the AI attack surface by using AI Security Exposure Management and supported integrations to remediate security exposures in AI assets.
-   Manage user and group role assignments, configure watchdogs with custom conditions, and access advanced settings directly from the Security Exposure Management Workspace.
-   Assign tags to security incidents, response tasks, vulnerable items, observables, IoCs, and security cases to define metadata and access control.
-   Normalize third-party source severity fields into standard ServiceNow severity values.

See [Unified Security Exposure Management \(USEM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/unified-security-exposure-management-landing-page.md) for more information.

## Activation and other requirements

-   **Activation information**

    Install Unified Security Exposure Management \(USEM\) by requesting it from the ServiceNow Store. Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

    Starting with the September 2026 release, Gemma 4 joins our growing portfolio of open-weight models available through Now LLM Service. The latest industry advancements are available alongside sovereignty-focused options. All models are hosted and governed by ServiceNow with the same infrastructure and data protections. Older models will remain available for existing published AI skills, agents, and agentic workflows, but will no longer be available for new development or configuration. For details, see the [KB3066214: ServiceNow Otto Model Upgrades](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3066214) article in the Now Support Knowledge Base.

-   **Additional requirements**

    The Security Support Common plugin is activated automatically when any of the plugins for the main Security Operations applications are activated. These applications include Unified Security Exposure Management \(USEM\), Security Incident Response, Threat Intelligence, and Configuration Compliance.

    Depending on your license, you can download and install Unified Security Exposure Management \(USEM\) Foundation, Advanced, or Prime applications from the ServiceNow Store. The ServiceNow Otto for Unified Security Exposure Management application \(sn\_vul\_ai\) is listed in the ServiceNow Store, but installs automatically when you download one of the Unified Security Exposure Management \(USEM\) product tiers: Foundation, Advanced, or Prime. Before the product tiers were introduced, you had to download and install the ServiceNow Otto for Unified Security Exposure Management application from the ServiceNow Store directly. When you update the ServiceNow Otto for Unified Security Exposure Management application, its dependency applications are automatically updated.


**Parent Topic:**[Security Operations release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/security-operations-rn-landing.md)

## December 2026

This release adds priority ratings with prioritization rules, lets you recalculate remediation target dates when a finding is reassigned to a different assignment group, adds Qualys Host Detection V2 integrations that use the Qualys Host List Detection API, changes how assignment groups are updated on findings and remediation tasks, and disables support for few scanner capabilities when the unified exposure pipeline is configured.

### What's new

-   **[Prioritize remediation based on your organization's urgency](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/sem-configure-prioritization-rules.md)**

    The Priority Calculator enables Vulnerability Managers to dynamically assign remediation priorities based on configurable prioritization rules that consider multiple risk factors and business context. For example, two findings with High severity may receive different priorities \(P1 and P2\) depending on factors such as internet exposure, Cybersecurity and Infrastructure Security Agency \(CISA\) Known Exploited Vulnerabilities \(KEV\) status, and asset criticality. Prioritization rules help your organization align remediation urgency with business risk and service level agreement \(SLA\) requirements.

-   **[Recalculate remediation target date on assignment group change](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/sem-configure-remediation-target-rules.md)**

    Vulnerability Managers can now configure the remediation target dates to automatically recalculate when a finding is reassigned to a different assignment group. This ensures that the newly assigned team receives an updated remediation target date based on the applicable SLA, avoiding inherited overdue or unrealistic target dates and providing sufficient time to remediate the finding.

-   **[Retrieve Qualys host detections using the Host Detection V2 integrations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/c_QualysVulnIntegration.md)**

    Host Detection Integration V2 and Comprehensive Host Detection Integration V2 retrieve host vulnerability detections from Qualys through the Qualys VMRS Host List Detection API. They support the same filters and workflows as the original integrations and write the same records, so your downstream rules keep working. V2 continues from the last run of the original integration, so you don't need to run a full pull. Comprehensive V2 retrieves detections of all statuses on a weekly schedule. V2 reduces the page size automatically when a page is too large, and fails a run instead of skipping data. It holds detections for hosts that aren't in your instance yet and applies them in a later run. V2 is optional, and the V2 integrations are inactive after you upgrade, so your existing integrations keep running until you choose to switch.

-   **[Data flow diagram for scanner integrations in the unified exposure pipeline](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/review-usem-integrations.md)**

    Get a visual insight into your scanner integrations and track the data across multiple ingestion stages. Each scanner is displayed as a node with its findings and asset counts.

-   **[Wiz AI Service Graph Connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/wiz-ai-sgc.md)**

    This integration imports AI inventory data from Wiz and populates the CMDB in your ServiceNow AI Platform instance. In addition to inventory data, this integration imports critical security metrics related to AI vulnerabilities and configuration issues into AI control tower.


### What's changed

-   **[Unassign a finding or remediation task](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/sem-unassign-finding.md)**

    Vulnerability Managers and Remediation Owners can now reassign findings and remediation tasks to the correct assignment group when they are incorrectly assigned to them or routed to the wrong group. Reassignment is supported directly from the Findings page and through Bulk Edit, helping ensure findings are routed to the appropriate teams for remediation.

-   **[Unsupported capabilities for unified exposure pipeline](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/integrating-usem.md)**

    The following capabilities available with direct scanner integrations aren't supported in the unified exposure pipeline. Scanner data is delivered as normalized and deduplicated exports from Unified Security Exposure Management \(USEM\), rather than through direct connections to scanners from the instance.

    -   Rescan: On-demand rescans can't be triggered from the instance because scanner connections are managed upstream by USEM.
    -   Granularity: Custom detection and vulnerable item keys can't be configured, including for container images. The pipeline uses predefined keys.
    -   Criticality Mapping: Custom criticality mappings aren't supported. Findings are consolidated by USEM rather than received from individual scanner sources.
    -   Technologies: The Technologies library is not populated because technology data is not imported through the pipeline.
    -   Reapply Lookup Rules: You can't re-run CI lookup rules on existing discovered items because they aren't associated with individual scanner integrations. CI lookup rules are applied automatically when assets are imported.
    -   Simulate CI Lookup Rules: You can't simulate CI matching for individual discovered items because matching is performed automatically during asset import, rather than through scanner-specific integrations.
    -   Get More Details: Additional details for application vulnerable items can't be fetched from scanners because the instance does not have direct scanner connectivity.

## November 2026

The ServiceNow® Unified Security Exposure Management \(USEM\) application enhances exposure management with role-based views, enabling faster decision-making, efficient task handling, and streamlined approvals. It centralizes workflows, improves visibility across exposures, and enforces governance through configurable rules. With consistent navigation and integrated configuration, USEM boosts productivity, collaboration, and control across security operations, delivering a unified experience for exposures across assets. USEM was enhanced and updated in the Brazil release.

### What's new

-   **[Unified exposure pipeline](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/integrating-usem.md)**

    Configure, monitor, and troubleshoot scanner integrations within the Unified Security Exposure Management \(USEM\) interface. It has a unified ingestion and normalization pipeline that normalizes assets and exposure findings from across scanners.

    The Security Assets view in the SEM workspace displays normalized and deduplicated assets reported by your security integrations. Each asset shows its risk rating, open findings, labels, and sources. The asset context enables USEM to create precise CIs in appropriate CMDB classes.

    **Note:** Th unified exposure pipeline can't be configured alongside the standard scanner integration applications from ServiceNow Store. You must disable all standard scanner integration applications and clear their data before using the unified exposure pipeline.

-   **[Fix Intelligence for Security Exposure Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/fix-intel-for-usem-landing.md)**

    Accelerate remediation using the deduplicated USEM exposure findings and fix guidance. Automatically identify and group findings by fixes, remediation categories, and software versions for fix-oriented remediation workflows.

    Each fix record gives the recommended remediation, such as a software package and version to update, with its category, related security advisories, and patch month. The fix record also shows the number of affected findings and assets, with a rolled-up risk score and risk rating. Use these details to prioritize fixes that reduce the most exposure.

    **Note:** It is available only when scanner integrations are configured using the unified exposure pipeline.


## October 2026

This release adds a Change Request approval path to scheduled patch deployments, and separates risk modification from exception requests.

### What's new

-   **[Schedule patch deployments through Change Request approval](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/vr-ws-patch-schedule-change-request.md)**

    Route patch deployments scheduled from remediation tasks through Change Request approval for Microsoft SCCM and HCL BigFix integrations. This lets you align patch deployment for critical vulnerabilities with your organization's change management approval process, and optionally deploy the patch automatically once the change is approved.

-   **[Modify risk rating in bulk](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/sem-modify-risk.md)**

    Vulnerability Admins can now modify risk rating directly on individual or bulk findings across host, application, or container vulnerable item, or on a remediation task without an approval workflow. Remediation Owners can also modify risk ratings, with changes routed through a change approval process. Associating a compensating control with the change is optional for all roles.


### What's changed

-   **Risk rating options are no longer part of exception or deferral requests**

    Changing a risk rating is no longer available from the Request Exception dialog, or from the Bulk Edit dialog by selecting **Mitigating Control in Place** as a deferral reason. Risk rating and compensating control fields have been removed from both. Use **Modify risk** or **Request risk modification**, according to your role, to change a risk rating instead for individual records or in bulk.


## September 2026

This release rolls up SSVC decision values from CVEs to third-party entries, automatically re-evaluates remediation tasks when a finding's preferred solution changes, and adds support for deploying multiple patches in a single Microsoft SCCM or HCL BigFix deployment.

### What's new

-   **[Enhancements to AI Security Exposure Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/ai-security-exposure-home.md)**
    -   Expanded AI posture findings for cloud assets. The system now stores and displays cloud account ID, region, and resource tags for AI assets hosted in cloud environments, including managed assets and agents. Cloud asset references are maintained for each discovered AI asset, enabling visibility into hosting relationships.
    -   Added remediation guidance and evidence for AI posture findings. Remediation steps for cloud configuration findings are now retrieved from Wiz and shown in a dedicated section within AI posture findings. Evidence provided by Wiz is also displayed in a scrollable section for review.
    -   Delta time supported for AI security findings integration. The integration now supports delta start time for importing findings, aligning with other Wiz integrations and improving data synchronization.
    -   Updated UI for AI posture findings. The posture rule description field is now split into a short description and a detailed description. The remediation section title is updated to "Remediation guidance," and an evidence section is added for findings. Metadata fields for managed AI assets are now displayed, including fallback to hosting asset or configuration item if direct values are unavailable.
    -   Added evidence mapping for the Wiz AI Security Findings integration. Updated the import set dictionary, REST message function, and "WizAISecurityFindingsProcessor" script include to capture and map finding evidence data from Wiz.
-   **[SSVC decision values roll up from CVEs to third-party entries](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/nvd-ssvc-enrichment.md)**

    USEM rolls up the Exploitation, Automatable, and Technical Impact SSVC \(Stakeholder-Specific Vulnerability Categorization\) values from CVE entries to the corresponding third-party entry \(TPE\) records. Changes to these values automatically trigger a risk score recalculation when the TPE risk calculator uses one or more of them.

-   **[Automatic re-evaluation of remediation tasks on Preferred solution change](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/sem-grouping-multiple-findings-remediation-tasks-processing.md)**

    Remediation tasks can now automatically re-evaluate findings when their Preferred solution changes, so items are regrouped into the appropriate remediation task without manual intervention. This helps keep remediation tasks accurate and reduces manual cleanup.

-   **[Deploy multiple patches to multiple collections with Microsoft SCCM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/mspatch-integration.md)**

    Deploy more than one patch to more than one collection in a single deployment, instead of one patch to one collection at a time. When you select more than one patch for a deployment, the integration automatically creates a Software Update Group in Microsoft SCCM to bundle the patches.

-   **[Deploy multiple patches to multiple computer groups with HCL BigFix](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/vr-bigfix-integration.md)**

    Deploy more than one patch to more than one computer group in a single deployment, instead of one patch to one computer group at a time.

-   **[Resolve AI exposure tasks in workflow with Employee Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/ai-security-exposure-employee-workflow.md)**

    AI Security Exposure Management integrates with Employee Center and third-party security tools to enable AI asset owners to remediate AI posture findings \(configuration issues\) directly through lightweight tasks.

-   **[Cisco AI Defense integration for AI security exposure management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/exploring-cisco-ai-defense-integration.md)**

    The Vulnerability Response Integration with Cisco AI Defense imports AI model vulnerabilities and AI model validation data \(results from automated red teaming or pentests\) into your ServiceNow AI Platform instance. You can use this data to detect security risks, drive remediation workflows, and verify compliance with AI security requirements.

-   **[Palo Alto Prisma AIRS AI Service Graph Connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/palo-alto-prisma-airs-ai-sgc.md)**

    This integration imports AI inventory data from Palo Alto Prisma AIRS and populates the CMDB in your ServiceNow AI Platform instance. In addition to inventory data, this integration imports key metrics related to AI model vulnerabilities, validation findings \(automated red teaming results\) that can be viewed in AI control tower.

-   **[Palo Alto Prisma AIRS Integration for AI Security Exposure Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/prisma-airs-integration.md)**

    Import AI security exposures such as model vulnerabilities, model validation findings \(automated red teaming alerts\), and posture findings \(configuration/policy violations\) into AI Security Exposure Management and automate workflows for remediation.

-   **[Configure the Wiz Test Results Integration to import AI findings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/wiz-test-result-tab-filters.md)**

    Import cloud configuration findings as Test Results into Configuration Compliance. Configuration issues related to AI assets, such as AI models and agents and AI security scans are routed into AI security exposure management tables \(AI posture findings\) if you have AI security exposure management activated.

-   **Attach findings to a penetration testing assessment request**

    Admins can now link pentest findings to existing pentest requests during manual upload, enabling consolidation of findings from multiple vendors under a single request.

-   **[Remove older SBOM records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/sbom-cleanup.md)**

    SBOM cleanup lets you create a one-time rule to purge older software bill of materials records that match specified conditions that you create. Cleanup runs are permanent and can't be reversed, and you must review the conditions you set carefully before running one.


