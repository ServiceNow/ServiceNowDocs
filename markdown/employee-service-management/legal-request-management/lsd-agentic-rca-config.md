---
title: Add restricted caller access privileges for accessing the legal request table
description: Create restricted caller access \(RCA\) privileges to ensure authorized access to the legal request table in the ServiceNow Otto for Legal Service Delivery \(LSD\) application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/legal-request-management/lsd-agentic-rca-config.html
release: australia
product: Legal Request Management
classification: legal-request-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 5
keywords: [Now Assist, ServiceNow Otto, generative AI]
breadcrumb: [Configure Triage request agentic workflow, Configure AI capabilities, Configure, Legal Request Management, Legal Service Delivery, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Add restricted caller access privileges for accessing the legal request table

Create restricted caller access \(RCA\) privileges to ensure authorized access to the legal request table in the ServiceNow Otto for Legal Service Delivery \(LSD\) application.

## Before you begin

Set the application scope to **Legal Request Management** in the application picker. For more information, see [Application picker](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/application-development/c_ApplicationPicker.md).

Role required: admin

## About this task

Before creating RCAs, verify whether they already exist. Navigate to **All** &gt; **System Applications** &gt; **Application Restricted Caller Access** and check the list. If the required RCAs are present, skip the following steps.

## Procedure

1.  Navigate to **All** &gt; **System Applications** &gt; **Application Restricted Caller Access**.

2.  Create an RCA for a script include.

    1.  Select **New**.

    2.  On the form, fill in the fields.

<table id="table_j4f_qxm_y2c"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Source Scope

</td><td>

Scope of the calling application. Select **AI Agents**.

</td></tr><tr><td>

Source Type

</td><td>

Type of record that is calling the application resource.Select **Script Include**.

</td></tr><tr><td>

Source Table

</td><td>

Table that contains the Source record.Select **Script Include \[sys\_script\_include\]**.

</td></tr><tr><td>

Source

</td><td>

Cross-scope record that is accessing a restricted application resource.-   Select Lookup Documents by using the list icon \(\[Omitted image "lookup-using-list.png"\] Alt text: Lookup Documents using list icon\).
-   In the field document, search and set the value as **Script Include: AiAgentRuntimeRequest**.


</td></tr><tr><td>

Status

</td><td>

Status of the access request. From the drop-down list, select **Allowed**.

</td></tr><tr><td>

Application

</td><td>

Application of the target resource. The field is automatically set to **Legal Request Management**.

</td></tr><tr><td>

Target Scope

</td><td>

Scope of the requested resource. Select **Legal Request Management**.

</td></tr><tr><td>

Target Type

</td><td>

Type of the requested resource. Select **Table: Legal Request**.

</td></tr><tr><td>

Operation

</td><td>

Operation that was performed on the target resource. Select **Read**.

</td></tr></tbody>
</table>    3.  Select **Submit**.

3.  Create an RCA for a short description.

    1.  Select **New**.

    2.  On the form, fill in the fields.

<table id="table_qt4_my3_cfc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Source Scope

</td><td>

Scope of the calling application. Select **Global**.

</td></tr><tr><td>

Source Type

</td><td>

Type of record that is calling the application resource.Select **GlideScopedEvaluator**.

</td></tr><tr><td>

Source Table

</td><td>

Table that contains the Source record.Select **Value \[sys\_variable\_value\]**.

</td></tr><tr><td>

Source

</td><td>

Cross-scope record that is accessing a restricted application resource.-   Select Lookup Documents by using the list icon \(\[Omitted image "lookup-using-list.png"\] Alt text: Lookup Documents using list icon\).
-   In the field document, search and set the value as **ebc48f5f3ba0e2108090d02c95e45adb**.


</td></tr><tr><td>

Status

</td><td>

Status of the access request. From the drop-down list, select **Allowed**.

</td></tr><tr><td>

Application

</td><td>

Application of the target resource. The field is automatically set to **Legal Request Management**.

</td></tr><tr><td>

Target Scope

</td><td>

Scope of the requested resource. Select **Legal Request Management**.

</td></tr><tr><td>

Target Type

</td><td>

Type of the requested resource. Select **Dictionary Entry: Short description**.

</td></tr><tr><td>

Operation

</td><td>

Operation that was performed on the target resource. Select **Read**.

</td></tr></tbody>
</table>    3.  Select **Submit**.

4.  Create an RCA for the description.

    1.  Select **New**.

    2.  On the form, fill in the fields.

<table id="table_kj4_2z3_cfc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Source Scope

</td><td>

Scope of the calling application. Select **Global**.

</td></tr><tr><td>

Source Type

</td><td>

Type of record that is calling the application resource.Select **GlideScopedEvaluator**.

</td></tr><tr><td>

Source Table

</td><td>

Table that contains the Source record.Select **Value \[sys\_variable\_value\]**.

</td></tr><tr><td>

Source

</td><td>

Cross-scope record that is accessing a restricted application resource.-   Select Lookup Documents by using the list icon \(\[Omitted image "lookup-using-list.png"\] Alt text: Lookup Documents using list icon\).
-   In the field document, search and set the value as **ebc48f5f3ba0e2108090d02c95e45adb**.


</td></tr><tr><td>

Status

</td><td>

Status of the access request. From the drop-down list, select **Allowed**.

</td></tr><tr><td>

Application

</td><td>

Application of the target resource. The field is automatically set to **Legal Request Management**.

</td></tr><tr><td>

Target Scope

</td><td>

Scope of the requested resource. Select **Legal Request Management**.

</td></tr><tr><td>

Target Type

</td><td>

Type of the requested resource. Select **Dictionary Entry: Description.**

</td></tr><tr><td>

Operation

</td><td>

Operation that was performed on the target resource. Select **Read**.

</td></tr></tbody>
</table>    3.  Select **Submit**.

5.  Create an RCA for a legal request.

    1.  Select **New**.

    2.  On the form, fill in the fields.

<table id="table_gsp_2z3_cfc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Source Scope

</td><td>

Scope of the calling application. Select **Global**.

</td></tr><tr><td>

Source Type

</td><td>

Type of record that is calling the application resource.Select **GlideScopedEvaluator**.

</td></tr><tr><td>

Source Table

</td><td>

Table that contains the Source record.Select **Value \[sys\_variable\_value\]**.

</td></tr><tr><td>

Source

</td><td>

Cross-scope record that is accessing a restricted application resource.-   Select Lookup Documents by using the list icon \(\[Omitted image "lookup-using-list.png"\] Alt text: Lookup Documents using list icon\).
-   In the field document, search and set the value as **ebc48f5f3ba0e2108090d02c95e45adb**.


</td></tr><tr><td>

Status

</td><td>

Status of the access request. From the drop-down list, select **Allowed**.

</td></tr><tr><td>

Application

</td><td>

Application of the target resource. The field is automatically set to **Legal Request Management**.

</td></tr><tr><td>

Target Scope

</td><td>

Scope of the requested resource. Select **Legal Request Management**.

</td></tr><tr><td>

Target Type

</td><td>

Type of the requested resource. Select **Table: Legal Request**

</td></tr><tr><td>

Operation

</td><td>

Operation that was performed on the target resource. Select **Read**.

</td></tr></tbody>
</table>    3.  Select **Submit**.

6.  Create an RCA for a category.

    1.  Select **New**.

    2.  On the form, fill in the fields.

<table id="table_pnf_5z3_cfc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Source Scope

</td><td>

Scope of the calling application. Select **Global**.

</td></tr><tr><td>

Source Type

</td><td>

Type of record that is calling the application resource.Select **GlideScopedEvaluator**.

</td></tr><tr><td>

Source Table

</td><td>

Table that contains the Source record.Select **Value \[sys\_variable\_value\]**.

</td></tr><tr><td>

Source

</td><td>

Cross-scope record that is accessing a restricted application resource.-   Select Lookup Documents by using the list icon \(\[Omitted image "lookup-using-list.png"\] Alt text: Lookup Documents using list icon\).
-   In the field document, search and set the value as **ebc48f5f3ba0e2108090d02c95e45adb**.


</td></tr><tr><td>

Status

</td><td>

Status of the access request. From the drop-down list, select **Allowed**.

</td></tr><tr><td>

Application

</td><td>

Application of the target resource. The field is automatically set to **Legal Request Management**.

</td></tr><tr><td>

Target Scope

</td><td>

Scope of the requested resource. Select **Legal Request Management**.

</td></tr><tr><td>

Target Type

</td><td>

Type of the requested resource. Select **Table: Category**.

</td></tr><tr><td>

Operation

</td><td>

Operation that was performed on the target resource. Select **Read**.

</td></tr></tbody>
</table>    3.  Select **Submit**.


**Parent Topic:**[Configure Triage legal requests agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-request-management/conf-transfer-legal-request-agent.md)

