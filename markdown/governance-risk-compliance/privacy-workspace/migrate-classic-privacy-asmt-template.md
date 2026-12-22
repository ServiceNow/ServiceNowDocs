---
title: Migrate from classic assessments to a smart assessments
description: Convert a classic Privacy Management assessment metric type into a Smart Assessment Engine \(SAE\) template.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/privacy-workspace/migrate-classic-privacy-asmt-template.html
release: brazil
product: Privacy Workspace
classification: privacy-workspace
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 5
keywords: [migrate assessment template, classic assessment, assessment metric type, template migration]
breadcrumb: [Configure smart assessments, Configure, Privacy Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Migrate from classic assessments to a smart assessments

Convert a classic Privacy Management assessment metric type into a Smart Assessment Engine \(SAE\) template.

## Before you begin

Ensure the following before you migrate a template:

-   The Smart Assessment Migration tools \(sn\_smart\_asmt\_mig\) plugin is installed.
-   The sn\_privacy.enable\_smart\_assessment system property is enabled, so that smart assessments are available in Privacy Management.
-   Identify the classic assessment metric type to convert, and convert any questions that use an unsupported metric type. For more information, see [Creating an assessment template from legacy assessment metric types](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/smart-assessment-engine/sae-asmnt-template-migrating.md).
-   Smart Assessment Engine runs on the same instance as the classic assessment metric type.

Role required: sn\_privacy.admin

## About this task

A migration creates one smart assessment template for each classic assessment metric type that you select. The new template holds the migrated sections, questions, and response options, and it has the draft state. You can review and publish the template before using it for privacy assessments.

Classic assessments and smart assessments use different names for the same parts of a questionnaire.

|Classic assessment term|Smart assessment term|
|-----------------------|---------------------|
|Assessment metric type|Assessment template|
|Metric category|Section|
|Metric|Question|
|Metric definition|Response option|

Some classic question formats have no smart assessment equivalent. Convert those questions to a supported format before you migrate, or add replacement questions to the template afterward. For the list of unsupported metric types, see [Creating an assessment template from legacy assessment metric types](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/smart-assessment-engine/sae-asmnt-template-migrating.md). For the field-level mapping, see [How legacy metric types are migrated to sections in templates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/smart-assessment-engine/sae-how-legacy-metrics-migrated.md).

The privacy mappings that surround a classic assessment don't migrate with the template. In smart assessments, you must rebuild these mappings as automations on the template. For steps, see [Add automations to a privacy assessment template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/add-automations-to-assessment-template.md).

## Procedure

1.  Navigate to **All** &gt; **Smart Assessment Engine** &gt; **Administration** &gt; **Template Migrations**.

2.  On the Assessment template migrations list, select **New**.

3.  In the form, fill in the fields.

<table id="table_nkg_2jy_2xb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Number

</td><td>

Unique number, starting with the text ATMIG, that the system assigned to the migration record for the metric type. You can use the number to search for the record.

</td></tr><tr><td>

Source metric type

</td><td>

Classic assessment template that you want to migrate to SAE.

</td></tr><tr><td>

Purpose

</td><td>

Purpose that the new assessment template should be a member of. Select **Privacy category** for screening and impact assessments.

</td></tr><tr><td>

Migration status

</td><td>

Value that changes as the template migration process proceeds.

-   New: Status of a template migration definition before you start migration.
-   In progress: Status for after you start the migration process, the process is in progress until it finishes.
-   Completed: Status of a template migration if all items \(metric type, metric categories, and metrics\) migrate, which means that the template is ready for you to review, update, and eventually publish.
-   Partially completed: Status when any of the downstream elements like the questions, sections, or metric category haven’t migrated successfully. In this case, you must address the errors and restart the migration process.
-   Errored: Status when an error occurs during the migration. In this case, you must address the errors and restart the migration process.


</td></tr><tr><td>

Target assessment template

</td><td>

New smart assessment template that the source metric type is migrated to. It cannot be edited. Once migration is complete, it is automatically populated with the new smart assessment template.**Important:** If the migration status is **Errored**, the field shows no value.

</td></tr></tbody>
</table>4.  Select **Migrate**.

5.  In the Confirmation dialog, select **OK**.

    The migration status changes to In progress, and then to Completed.


## Result

-   The Section migrations tab is updated with the migrated data. You can view the data that was migrated from the metric type to the Smart Assessment Engine assessment template in the related lists on the Assessment template migration form. See [Results of migrating a metric category to an assessment template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/smart-assessment-engine/sae-migrate-asmnt-template-form.md).
-   The migrated template appears in the Assessment Workspace to be used by privacy analysts to send assessments.

## What to do next

In the Assessment Workspace, review and update the General and Questions tabs of the migrated template.

**Note:** For screening assessments, the **Assessment targets** field must specify Entity and Privacy assessment tables. For other kinds of assessments, it should specify Processing activity and Privacy assessment tables.

Once complete, publish the migrated template and then add automations to it. Then, in the Privacy Workspace, create an active assessment template configuration record for it. For steps, see:

-   [Configure smart assessment templates for screening assessments](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/configure-a-smart-assessment-template.md)
-   [Configure smart assessment templates for impact assessments](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/configure-smart-assessment-template-for-impact-assessment.md)

**Parent Topic:**[Configuring smart assessments for Privacy Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/configure-smart-assessments-prm.md)

**Related topics**  


[Migrate a legacy metric type to an assessment template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/smart-assessment-engine/sae-asmnt-tmplt-migrate-metrics-to.md)

[Create a privacy assessment template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/create-a-smart-assessment-template.md)

