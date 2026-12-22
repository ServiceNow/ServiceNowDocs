---
title: Enterprise Change Governance release notes
description: The ServiceNow Enterprise Change Governance application helps regulated organizations govern material changes by connecting Strategic Portfolio Management projects with Integrated Risk Management assessments. See the following sections for release notes by version.Govern changes end to end by flagging them on demands and projects, assessing risk, and reviewing evidence in one place.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/enterprise-change-governance-rn.html
release: brazil
topic_type: topic
last_updated: "2026-12-10"
reading_time_minutes: 2
keywords: [Enterprise Change Governance, governed change, Evidence Container, risk assessment project, Risk Heatmap, Smart Assessment, Integrated Risk Management, Enterprise Change Governance, governed change, Evidence Container, risk assessment project, Risk Heatmap, Smart Assessment]
breadcrumb: [Strategic Portfolio Management release notes, Product release notes]
---

# Enterprise Change Governance release notes

The ServiceNow® Enterprise Change Governance application helps regulated organizations govern material changes by connecting Strategic Portfolio Management projects with Integrated Risk Management assessments. See the following sections for release notes by version.

## About Enterprise Change Governance

-   Flag changes that need enhanced oversight using the Governed Change field on demands and projects, and carry the value to the project when a demand is promoted.
-   Apply the right Smart Assessment template to each demand by mapping templates to demand conditions.
-   Create Integrated Risk Management project entities for governed projects, with an optional link to a product entity.
-   Create risk assessment projects from a governed project with the risk assessment methodology and Define step prefilled, and view project risk on an embedded Risk Heatmap.
-   Review all governance evidence for a project in one Evidence Container view with dependencies, change controls, assessments, and risks.

See  for more information.

## Activation and other requirements

-   **Activation information**

    The Enterprise Change Governance plugin \(com.snc.spm\_governed\_change\_mgmt\) provides this application.

-   **Additional requirements**

    Enterprise Change Governance requires Project Workspace, Smart Assessments, SPW \(sn\_align\_ws\), and Integrated Risk Management \(sn\_grc, sn\_risk, sn\_risk\_advanced, sn\_risk\_workspace\).


**Parent Topic:**[Strategic Portfolio Management release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/it-business-management-rn-landing.md)

## Version 2.0

Govern changes end to end by flagging them on demands and projects, assessing risk, and reviewing evidence in one place.

### What's new

-   **Governed Change field**

    Identify changes that need enhanced oversight by setting the Governed Change field on demands and projects to Governed, Not governed, or Exempt. Avoid re-entering the value, because it passes to the project when you promote a demand.

-   **Smart Assessment template mapping for demands**

    Ensure each demand gets the right assessment by mapping Smart Assessment templates to demand conditions. Control which template applies first by setting the order of mappings, and use a mapping with no condition as the fallback.

-   **Integrated Risk Management entities for governed projects**

    Reduce manual setup because governed projects automatically become Integrated Risk Management project entities. Group projects under a product entity by using the optional product link.

-   **Evidence Container view**

    Gain a single view of governance evidence for a governed project in Project Workspace and SPW. Review dependencies, change controls, governed change assessments, enterprise risks, and risk assessment projects from one set of tabs. Protect risk records, because the Enterprise Risks and Risk Assessment Projects tabs appear only to users with a risk manager role.

-   **Risk assessment projects for governed projects**

    Save setup time by creating a risk assessment project from a governed project, with the methodology and Define step prefilled. Standardize assessments by configuring one global risk assessment methodology, which you must set before you can create a risk assessment project.

-   **Risk Heatmap**

    Monitor risk exposure for a governed project from the embedded Risk Heatmap tab in Project Workspace. Focus the view by selecting a risk assessment methodology.


### Plugin information

-   **New plugins**

    Enterprise Change Governance \(com.snc.spm\_governed\_change\_mgmt\): Govern changes by linking Strategic Portfolio Management projects to Integrated Risk Management risk assessments and evidence.


