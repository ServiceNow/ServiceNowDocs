---
title: Create a document template for Grants Management
description: Create the HTML and PDF document templates that Grants Management uses for result letters, merit review summaries, and deliverables.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-config-gmp-create-doc-template.html
release: brazil
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 4
keywords: [document template, result letter template, deliverable template]
breadcrumb: [Foundation, Grants Management, Playbooks and Solutions, Configure agent workspaces, Configure, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a document template for Grants Management

Create the HTML and PDF document templates that Grants Management uses for result letters, merit review summaries, and deliverables.

## Before you begin

Role required: sn\_svc\_appl\_pgm\_mg.grant\_program\_manager or admin

## About this task

Grants Management uses document templates in these places:

|Use|Template type|Where the grant program manager selects it|
|---|-------------|------------------------------------------|
|Acceptance, ineligible, and rejection letters|HTML|The grant program's result letter templates. See [Create a Grants Program results letter template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-configure-results-template.md). Available by default.|
|Merit review summary|HTML|The grant program's **Merit review summary template** field. Available by default.|
|Deliverables on performance milestones and disbursements|PDF|The **Template** field of a deliverable on the **Award setup** tab of the grant program. Not available by default.|

The letter and merit review summary fields accept any template, but only an HTML template generates the letter or the summary. For full details on the template forms, see [Configure an HTML document template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/configure-HTML-doc-template.md) and [Configure a PDF document template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/configure-editable-pdf.md).

## Procedure

1.  Navigate to **All** &gt; **Document Templates** &gt; **All Document Templates**.

2.  Select **New**.

3.  Select **HTML Document Template** or **PDF Document Template**.

4.  On the form, fill in the fields.

<table id="psds-config-gmp-create-doc-template-table-fields"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Required. Name of the template. Grant program managers see this name when they select the template.

</td></tr><tr><td>

Table

</td><td>

Required. Table that the template gets its data from. For result letters and merit review summaries, select **Grants Management Case \[sn\_gsm\_grants\_mgmt\_case\]**. For deliverables, select **Document Verification \[sn\_doc\_processor\_verification\_task\]**.

</td></tr><tr><td>

Category

</td><td>

Document category that contains the template. Select from the categories on the instance.

</td></tr><tr><td>

Application

</td><td>

Scope of the application that owns the document template. This field is read-only.

</td></tr><tr><td>

State

</td><td>

Current state of the document template. A new template is in the **Draft** state. This field is read-only.-   **Draft**: The document template is not yet published.
-   **Editing**: Someone is editing the document template after publication.
-   **Published**: Services and cases can use the document template.


</td></tr><tr><td>

User criteria

</td><td>

Audience criteria for the document.

</td></tr><tr><td>

Template date format

</td><td>

Format in which dates appear when the system previews or generates a document.

</td></tr><tr><td>

Acknowledgement text

</td><td>

Text that prompts the user to select a check box when submitting a filled document.

</td></tr><tr><td>

Table of contents

</td><td>

HTML templates only. Table of contents to include in the document.

</td></tr><tr><td>

Page number

</td><td>

HTML templates only. Page number format to include in the document.

</td></tr><tr><td>

Header image, height and position

</td><td>

HTML templates only. An image shown at the top of the document, its height, and where it sits.

</td></tr><tr><td>

Body

</td><td>

Required. HTML templates only. Content of the document. Use **Select variables** to insert field values from the selected table. The output of an HTML template is sanitized, and unsupported or unsafe HTML is removed.

</td></tr><tr><td>

Template language

</td><td>

Required. Language that the system uses when the system previews or generates a document. For an HTML template, the system uses it for both full template translation and translation of fillable fields. For a PDF template, the system uses it for translation of fillable fields only. The translation feature works only when the instance has the language plug-ins installed.

</td></tr><tr><td>

Signing type

</td><td>

Application used to sign or fill the document. The default is **ServiceNow Sign**. Other signing types are available only when the instance has their integration plug-ins installed.

</td></tr><tr><td>

Attachment type

</td><td>

PDF templates only. Upload a new document or select a document from Managed Documents.

</td></tr><tr><td>

Document

</td><td>

PDF templates only. Required. The PDF file that the template uses. This field appears when Attachment type is Upload new document.

</td></tr><tr><td>

Document revision

</td><td>

PDF templates only. A document from Managed Documents. This field appears when **Attachment type is Select from document revision**.

</td></tr><tr><td>

Active

</td><td>

PDF templates only. Enables the template for use. This field is selected by default.

</td></tr><tr><td>

Source template

</td><td>

PDF templates only. Source template that the system copied to create the current template. This field is read-only.

</td></tr></tbody>
</table>5.  Select **Submit**.

6.  When the template is ready to use, select **Publish**.


## Result

The template appears under **Document Templates** &gt; **All Document Templates**, and the grant program manager can select it for result letters, merit review summaries, or deliverables.

**Parent Topic:**[Configure Grants Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-foundation.md)

**Previous topic:**[Configure Restricted Caller Access \(RCA\) for Document Templates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-fdtn-doc-template-rca.md)

**Next topic:**[Change a notification](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-change-notification.md)

**Related topics**  


[Create a Grants Program results letter template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-configure-results-template.md)

[Configure Restricted Caller Access \(RCA\) for Document Templates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-fdtn-doc-template-rca.md)

[Document Templates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/document-templates-overview.md)

