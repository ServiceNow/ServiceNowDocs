---
title: Submit COI request using ServiceNow Otto conversational intake
description: Submit Conflict of Interest \(COI\) requests through natural language conversations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/legal-conflict-of-interest/now-assist-lsd-convi.html
release: australia
product: Legal Conflict of Interest
classification: legal-conflict-of-interest
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [Now Assist, ServiceNow Otto, generative AI]
breadcrumb: [Submit COI requests, Use, Legal Conflict of Interest, Legal Service Delivery Practice Applications, Legal Service Delivery, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Submit COI request using ServiceNow Otto conversational intake

Submit Conflict of Interest \(COI\) requests through natural language conversations.

## Before you begin

Role required: sn\_lg\_ops.legal\_user

## About this task

Legal Conflict of Interest \(COI\) enables you to manage the disclosure, approval, and registry of conflict of interest that might arise from employees having competing interests or loyalties. You can submit COI requests using any of the following methods in the Employee Center:

-   Employee Center COI intake form.
-   Conversational intake interface from the ServiceNow Otto in Virtual Agent.

This topic describes how to submit a COI request using the conversational interface. The conversational intake functionality is available only when you have installed and configured Legal Service Delivery - Prime plugin \(sn\_lg\_ai\_prime\) that is a paid application.

For more information on how to submit a COI request using Employee Center intake form, see [Submit COI request form Employee Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-conflict-of-interest/submit-coi-disclosure-request.md)

## Procedure

1.  Navigate to **All** &gt; **Employee Center**.

2.  Select the ServiceNow Otto panel icon \(\[Omitted image "lsd-coi-nap-icon.png"\] Alt text: ServiceNow Otto Panel icon\).

3.  Enter a message in the chat to indicate that you want to report disclose a conflict of interest.

    Example: I need to disclose an employment opportunity for Acme, a for-profit services company, for an 18-month starting 2026-04- 01 and ending 2027-09-30. The organization is not family-owned. My role will involve providing technical services on a project basis.

    \[Omitted image "lsd-coi-chat-start.png"\] Alt text: Enter message in chat with the details of COI

4.  The message is analyzed and you are presented with suggestions, including an option to initiate a COI request.

    \[Omitted image "lsd-coi-converse-getstarted.png"\] Alt text: Option to initiate COI request

5.  Select **Get started**.

    Relevant follow-up questions are prompted to gather additional details.

6.  Respond to the follow-up questions with the relevant details.

    After all relevant details are gathered, a summary is displayed with an option to submit the request.

    \[Omitted image "lsd-coi-converse-submit-conf.png"\] Alt text: Confirmation for submitting a request

7.  Review the summary and select **Submit** when the details are as required.

    The request is submitted and you can view it from the Employee Center. The system evaluates the COI request to determine risk. Low‑risk requests are auto‑approved, while medium‑ and high‑risk requests are routed for approval.

    \[Omitted image "lsd-coi-converse-req-submitted.png"\] Alt text: Review the request summary before submitting the request

    For more information, see [Approve or reject a conflict of interest disclosure request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-conflict-of-interest/approve-reject-coi-request.md)


## Result

When an employee submits a COI disclosure the risk assessment utility evaluates the submission against a set of predefined risk factor. Each risk factor contributes to an overall risk score, which determines the risk level \(Low, Medium, or High\) and the corresponding approval routing. The risk level determines whether the request needs approval or can be auto-approved. For more information in how to manage COI requests, see [Approve or reject a conflict of interest disclosure request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-conflict-of-interest/approve-reject-coi-request.md).

**Parent Topic:**[Submit COI requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-conflict-of-interest/submit-coi-requests.md)

