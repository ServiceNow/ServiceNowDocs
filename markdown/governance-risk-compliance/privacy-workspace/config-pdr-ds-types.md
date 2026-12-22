---
title: Configure the data subject types for a jurisdiction
description: Specify which data subject types the external-facing Personal Data Rights \(PDR\) form offers in each location, so the form presents only the data subject types that local regulation supports.
locale: en-us
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/privacy-workspace/config-pdr-ds-types.html
release: brazil
product: Privacy Workspace
classification: privacy-workspace
topic_type: task
last_updated: "2026-12-03"
reading_time_minutes: 2
keywords: [PDR data subject type, data subject mapping]
breadcrumb: [Configure the external-facing PDR form, Configure, Personal Data Rights \(PDR\), Privacy Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Configure the data subject types for a jurisdiction

Specify which data subject types the external-facing Personal Data Rights \(PDR\) form offers in each location, so the form presents only the data subject types that local regulation supports.

## Before you begin

Verify that a jurisdiction record exists for the location that you want to configure. The jurisdiction stays inactive until you finish mapping data subject types to it.

Role required: sn\_grc\_pdr.pdr\_admin

## About this task

A data subject type identifies the relationship that the requester has with your organization, such as customer, ex-employee, or third-party individual. The data subject types that the public form lists depend on the location that the requester selects. Add a data subject type mapping under each location to control this list.

## Procedure

1.  Navigate to **All** &gt; **Personal Data Rights** &gt; **External form configuration**.

2.  Open the active external form configuration record.

3.  From the PDR external facing form location configs related list, open the jurisdiction record to which you want to map data subject types.

4.  In the PDR external facing form data subject maps related list, select **New**.

5.  In the **Data subject types** field, select the data subject types that the external-facing form should offer for this location.

    You can add more than one data subject type to a single mapping.

    **Note:** Leave the **Active** option cleared. You can activate the data subject types only after you map a request type to it.

6.  Select **Submit**.

    A new but inactive data subject type mapping appears in the PDR external facing form data subject maps related list.

7.  Map at least one request type to the data subject type.

    For steps, see [Map request types to data subjects for a jurisdiction](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/map-request-type-to-ds.md).

8.  Activate the data subject type mapping.

    1.  Return to the data subject mapping from the PDR external facing form data subject maps related list.

    2.  Select the **Active** option.

    3.  Select **Update**.


## Result

Requesters raising a PDR request from this jurisdiction now see only the data subject types that you have mapped here.

## What to do next

Activate the jurisdiction that holds this mapping. For steps, see [Configure jurisdictions for the external-facing Personal Data Rights form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/config-pdr-location.md).

**Parent Topic:**[External-facing Personal Data Rights form configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/configure-pdr-ext-form.md)

