---
title: Create a risk assessment project for a governed project
description: Create a risk assessment project so that your governance group can assess the risks in its scope and produce a residual risk score for the change.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-business-management/create-risk-assessment-project.html
release: australia
topic_type: task
last_updated: "2026-12-13"
reading_time_minutes: 2
keywords: [risk assessment project, residual risk]
breadcrumb: [Use, Enterprise Change Governance, Strategic Portfolio Management]
---

# Create a risk assessment project for a governed project

Create a risk assessment project so that your governance group can assess the risks in its scope and produce a residual risk score for the change.

## Before you begin

-   Configure a risk assessment methodology. This methodology drives the list of questions and the sections in risk assessment projects. For more information, see [https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/spm-config-console-modules.md](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/spm-config-console-modules.md).
-   The enterprise risks for the change are identified on the governed project.
-   Role required: \[OXY-PLACEHOLDER: the risk manager role that gates the Risk Assessment Projects tab\]

## About this task

A governed project can have more than one risk assessment project. Each governance group creates its own and assesses only the risks for which it is responsible. For example, a cybersecurity group pulls in and weighs the cybersecurity risks and leaves the rest.

The project supplies the context for the assessment, so the methodology and the first step are filled in for you.

## Procedure

1.  Open a governed project in Project Workspace.

2.  Select the **Risk Assessment Projects** tab.

3.  Select **New**.

    The configured risk assessment methodology is selected for you, and the Context step is filled in based on the selected risk assessment methodology.

    -   **What happens when no methodology is configured**

        Risk assessment projects creation is blocked and the following message appears.

        ```
        Configure a risk assessment methodology before creating a risk assessment project.
        ```

        Ask an administrator to configure the methodology, then try again.

4.  Complete the Details and Stakeholders steps.

    For more information about the form fields, see [Field descriptions for Details and Stakeholders steps in RAP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/details-stakeholders-rap-form.md).


## Result

The risk assessment project is created and appears on the **Risk Assessment Projects** tab. Its name follows the pattern `Risk assessment for "<project>" - <Month YYYY>`.

Your group can now rate the impact of each risk, review the related controls, and record whether those controls are effective. The methodology computes a residual risk score of high, medium, or low.

## What to do next

-   **Reassessing after controls are in place**

    A residual risk score that is still high means the change needs more controls. After those controls are in place, create another risk assessment project to reassess the same risks and update the score.

    No automation runs when the residual risk score changes.


