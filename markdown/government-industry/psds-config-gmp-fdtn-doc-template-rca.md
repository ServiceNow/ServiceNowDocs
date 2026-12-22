---
title: Configure Restricted Caller Access \(RCA\) for Document Templates
description: Allow secure, controlled access for generating results letters.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-config-gmp-fdtn-doc-template-rca.html
release: brazil
topic_type: task
last_updated: "2026-03-17"
reading_time_minutes: 2
breadcrumb: [Foundation, Grants Management, Playbooks and Solutions, Configure agent workspaces, Configure, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure Restricted Caller Access \(RCA\) for Document Templates

Allow secure, controlled access for generating results letters.

## Before you begin

Role required: admin

**Note:** Set the application scope to **Document Templates** by selecting the application picker \(\[Omitted image "globe-fill-24.svg"\]\) in the Unified Navigation bar, then **Application Scope** &gt; **Document Templates**. The default scope is Global.

## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **Application Restricted Caller Access**.

2.  Select **New**.

3.  On the form, fill in the fields with the following information.

    |Field|Entry|
    |-----|-----|
    |Source Scope|Grants Management Playbook|
    |Source Type|Script Include|
    |Source|GrantManagementUtilImpl|
    |Status|Allowed|
    |Target Scope|Document Templates|
    |Target Type|Table|
    |Target|Table: HTML Template|
    |Operation|Read|

4.  Select **Submit**.

5.  Select **New**.

6.  On the form, fill in the fields with the following information.

    |Field|Entry|
    |-----|-----|
    |Source Scope|Grants Management Playbook|
    |Source Type|Script Include|
    |Source|GrantManagementUtilImpl|
    |Status|Allowed|
    |Target Scope|Document Templates|
    |Target Type|Script Include|
    |Target|Script Include: HtmlTemplateUtils|
    |Operation|Execute API|

7.  Select **Submit**.


## Result

RCA access for Document Templates has now been configured.

**Allow award deliverables to use document templates**

When a grant program manager configures the deliverables of a performance milestone or a disbursement in the **Award setup** tab, this error can appear. It also appears on the milestone and disbursement records: `Read operation on table 'sn_doc_pdf_template' from scope 'Service Applicant Information' was denied. The application 'Document Templates' must declare a Restricted Caller Access privilege. Please contact the application admin to update their access requests.`

The error is a cross-scope access error. The application already created the access record, and it stays in the **Requested** state until an administrator allows it. To allow the access record:

1.  Set the application scope to **Document Templates**, as in the first step of this task.
2.  Navigate to **All** &gt; **System Applications** &gt; **Application Restricted Caller Access**.
3.  Open the record in the **Requested** state that has the source scope **Service Applicant Information** and the target table `sn_doc_pdf_template`.
4.  Change **Status** to **Allowed**, and then select **Update**.

The error no longer appears.

## What to do next

You can now set up the grant program.

**Parent Topic:**[Configure Grants Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-foundation.md)

**Previous topic:**[Configure the related party extension point in Grants Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-fdtn-rpmanagement-ext-pt.md)

**Next topic:**[Create a document template for Grants Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-create-doc-template.md)

