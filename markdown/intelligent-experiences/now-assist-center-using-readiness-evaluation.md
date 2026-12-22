---
title: Increasing AI readiness in AI Admin Center
description: Use AI readiness assessments to help you find actionable items in your implementation preparation and direct links to improve those areas.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/now-assist-center-using-readiness-evaluation.html
release: brazil
topic_type: concept
last_updated: "2026-12-04"
reading_time_minutes: 4
keywords: [AI Admin Center, Now Assist Center, AI, AI setup]
breadcrumb: [AI Admin Center, Getting started with AI, Enable AI Experiences]
---

# Increasing AI readiness in AI Admin Center

Use AI readiness assessments to help you find actionable items in your implementation preparation and direct links to improve those areas.

## AI readiness overview

AI readiness assessments help you determine the readiness of your organization's instance to implement generative and agentic AI features. They enable you to assess whether updates, installations, or customizations of your instance could affect implementation.

The AI readiness assessments jobs automate assessment processes, evaluate data readiness, and provide actionable insights with links to help you more quickly prepare for AI adoption.

The AI readiness assessment evaluates and assesses the following areas of your instance for AI implementation readiness.

-   AI agents and agentic workflows
    -   Agentic AI for IT Service Management \(ITSM\)
    -   Agentic AI for Customer Service Management \(CSM\)
    -   Agentic AI for HR Service Delivery \(HRSD\)
-   Generative AI capabilities
    -   ServiceNow Otto for AI Search
    -   ServiceNow Otto for Virtual Agent \(VA\)

        Assistant health checks find configuration problems that can stop an assistant from answering, appearing in chat, or upgrading cleanly.

        For more information, see [Assistant assessment check results](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/assistant-health-check-results.md)Assistant health check results.

    -   ServiceNow Otto for IT Service Management \(ITSM\)
    -   ServiceNow Otto for Customer Service Management \(CSM\)
    -   ServiceNow Otto for HR Service Delivery \(HRSD\)

## AI adoption health assessment

The AI adoption health assessment checks whether the AI applications entitled for your instance are installed, licensed, and on a current version. The analysis also checks your applications for mapping issues and performance issues.

The results of the assessment appear in the **Adoption health** tab of the AI readiness page. The **Adoption health** tab shows the results of the assessment in the following sections.

-   Summary counts showing the number of all AI applications checked, applications with a critical status, applications with a warning status, and applications that are recommended for installation.
-   A list of all your entitled AI applications, with one row for each application.

    The list provides the assessment results in the following columns.


<table id="table_ntz_bh2_llc"><thead><tr><th>

Column

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Application

</td><td>

Displays the application name and ID.

 Select a row to expand or collapse an application description.

</td></tr><tr><td>

Licensed

</td><td>

Displays a check mark icon \(\[Omitted image "icon-aiac-lux-readiness-pass.png"\] Alt text:\) if the application is licensed or an x icon \(\[Omitted image "icon-aiac-lux-readiness-fail.png"\] Alt text:\) if it isn’t licensed.

</td></tr><tr><td>

Healthy

</td><td>

Displays a check mark icon \(\[Omitted image "icon-aiac-lux-readiness-pass.png"\] Alt text:\) if the application is considered healthy or an x icon \(\[Omitted image "icon-aiac-lux-readiness-fail.png"\] Alt text:\) if it isn’t healthy. The field is empty if the application isn’t installed.

 Health is determined if the application is licensed, installed, up to date, and has no issues.

</td></tr><tr><td>

Latest version

</td><td>

Displays a check mark icon \(\[Omitted image "icon-aiac-lux-readiness-pass.png"\] Alt text:\) if the latest version of the application is installed. The field displays an x icon \(\[Omitted image "icon-aiac-lux-readiness-fail.png"\] Alt text:\) if the application is installed, but not the latest version. The field is empty if the application isn’t installed.

</td></tr><tr><td>

Action required

</td><td>

Indicates the required action to take, if any. For example, it will say **Update** when a newer version of an application is available.

 The field is empty if the application isn’t installed and isn’t licensed.

</td></tr><tr><td>

Status

</td><td>

Displays the status of the application.

-   **Not licensed**: The application isn’t installed and isn’t licensed.
-   **Warning**: The application is installed but requires a version update.
-   **Recommended**: The application is licensed but not yet installed.
-   **Healthy**: The application is licensed, installed, up to date, and has no issues.

</td></tr><tr><td>

Actions

</td><td>

Provides a link to go to the ServiceNow® Store or the application page in Application Manager to install the application.

</td></tr></tbody>
</table>## Data quality assessment

The data quality assessment checks the instance data and configurations across the installed products and the tables that AI capabilities depend on. The assessment identifies the conditions that prevent or degrade an AI implementation and rates each finding to help you prioritize the important conditions to correct.

The results of the assessment appear in the **Data quality** tab of the AI readiness page. The **Data quality** tab shows the results of the assessment in the following sections.

-   Summary charts showing the number of critical, warning, and passing data quality checks along with the total number of checks for that domain.
-   A list of each data quality check performed along with its rating and domain.

    The list provides the assessment results in the following columns.


<table id="table_plc_fl2_llc"><thead><tr><th>

Column

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Assessment checks

</td><td>

Name of the data quality check performed.

 Select a row to expand or collapse a description of the condition detected on your instance.

 The description may include links to pages where you can take action to remediate the condition.

</td></tr><tr><td>

Rating

</td><td>

Displays the rating applied to the finding.

-   Critical: A condition that blocks an AI implementation.
-   Warning: A condition that functions but operates below optimal.
-   Passing: A suitable condition for AI implementation.

</td></tr><tr><td>

Domain

</td><td>

The domain where the data quality check applies.

</td></tr></tbody>
</table>-   **[Run the AI readiness assessment job in AI Admin Center \(Next Experience UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-center-run-assessment-job.md)**  
Run the AI readiness assessment to analyze your instance and evaluate its readiness for AI adoption.
-   **[Run the AI readiness assessment job in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-lux-run-assessment-job.md)**  
Run the AI readiness assessment to analyze your instance and evaluate its readiness for AI adoption.
-   **[View an AI readiness assessment in AI Admin Center \(Next Experience UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/view-ai-readiness-now-assist-center.md)**  
Review the results of readiness assessments run for your instance.
-   **[View your AI readiness in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-lux-view-ai-readiness.md)**  
Review the results of readiness assessments run for your instance.
-   **[Plan an instance upgrade \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-admin-center-plan-upgrade.md)**  
Run an upgrade readiness pre-check and evaluate the current version against the target version to determine if you're ready to upgrade your instance.

**Parent Topic:**[AI Admin Center \(formerly Now Assist Center\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-center-landing-page.md)

