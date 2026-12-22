---
title: Case summarization using Now Assist
description: Generate a case summary and quickly understand the case context by using the case summarization skill in Now Assist.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/healthcare-life-sciences/healthcare-and-life-sciences-service-management-core/hcls-now-assist.html
release: brazil
product: Healthcare and Life Sciences Service Management Core
classification: healthcare-and-life-sciences-service-management-core
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Manage healthcare requests in Workspace, Healthcare and Life Sciences Service Management Core, Healthcare and Life Sciences Service Management, Healthcare and Life Sciences]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Case summarization using Now Assist

Generate a case summary and quickly understand the case context by using the case summarization skill in Now Assist.

The Healthcare and Life Sciences Service Management Core application leverages the generative AI capabilities of Now Assist from Customer Service Management to provide case summarization within Workspace.

Case summarization provides you with a concise summary of any type of HCLS case which includes the case issue, actions taken, and resolution details. This skill allows you to do the following:

-   Generate an initial summary of a case so that you can understand the case context.
-   Summarize all the work that has been done on a case.

Access to case summarization can be granted to HCLS users by either of the following roles:

-   sn\_customerservice\_agent
-   sn\_customerservice.consumer\_agent

Now Assist can be configured for any type of HCLS case.

## Using case summarization in HCLS

\[Omitted image "hcls-case-summarizartion-option.png"\] Alt text: The Now Assist panel in Workspace prior to generating a summary.

The case summary panel is displayed on the Overview tab.

Click Summarize to generate a summary based on the following field inputs:

-   Short description
-   Description
-   Work notes
-   Additional comments

\[Omitted image "hcls-case-summarization-complete.png"\] Alt text: The Now Assist case summarization summary panel after generating a summary.

The summary displays in the case summary panel once generated. Users can give feedback and share the summary to their work notes.

**Note:** UI Builder can be used to configure the placement of the Case Summary panel within the HCLS case form. For more information, see [Configure UI Builder workspace experiences](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder-workspace-settings.md).

For more information on using this capability, see [Summarize case insights by using ServiceNow Otto for Customer Service Management \(CSM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/now-assist-csm-summarize-case.md).

For information on how to configure Now Assist to use the case summarixation skill, see [Configuring ServiceNow Otto for Customer Service Management \(CSM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/now-assist-csm-configuring.md).

