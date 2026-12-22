---
title: Monitor the submission results in the sandbox
description: Results for all Sandbox submissions are shown in the Sandbox Submission Results tab for every security incident.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/view-sandbox-submission-results.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 1
keywords: [CrowdStrike Falcon Sandbox, file analysis, security incident response]
breadcrumb: [CrowdStrike Falcon X Sandbox integration, Security Incident Response integrations, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Monitor the submission results in the sandbox

Results for all Sandbox submissions are shown in the **Sandbox Submission Results** tab for every security incident.

## Before you begin

Role required: sn\_si.analyst

## Procedure

1.  Open the security incident that you're working with and verify that the sandbox submission is successful.

2.  Review the Work notes for more information and learn how to proceed if you can't verify that the scan is successful.

3.  Either select the complete results link in the Work notes or at the bottom of the security incident, navigate to **Show All Related Lists**&gt; **Sandbox Submission Results**.

    Results are displayed in the **Sandbox Submission Results** tab.

4.  Select open any record to view the complete sandbox analysis.

    \[Omitted image "sandbox-submission-results-new.png"\] Alt text: Review the sandbox submission results.

5.  Select **Resubmit to Sandbox** to reprocess the observable.


## Result

-   The **Threat lookup results** tab provides the threat assessment, including malicious findings, threat scores, and additional details. These details are provided in the standard threat lookup format structure for all ServiceNow threat lookup integrations.
-   The **Indicators of compromise** tab provides the malicious or suspicious sandbox results with the Confidence scores. The Confidence scores are similar to other Indicator information that is stored in the ServiceNow platform. Indicators that are classified as informational are not included in this tab.
-   The external link provides you with a view the Sandbox results in the CrowdStrike Falcon X Sandbox portal.

    **Note:** This option requires that you have the CrowdStrike Falcon X Sandbox role to view the results.


You can also monitor the sandbox submission results for all security incidents by navigating to **CrowdStrike Falcon Sandbox** &gt; **Sandbox Submission Results**.

