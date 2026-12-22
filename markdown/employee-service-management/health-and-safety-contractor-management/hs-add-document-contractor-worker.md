---
title: Add a document to a contractor worker
description: Add any documents collected from a contractor worker or related to this contractor worker.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/health-and-safety-contractor-management/hs-add-document-contractor-worker.html
release: brazil
product: Health and Safety Contractor Management
classification: health-and-safety-contractor-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Manage contractors, Health and Safety Contractor Management, Health and Safety, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Add a document to a contractor worker

Add any documents collected from a contractor worker or related to this contractor worker.

## Before you begin

Role required: sn\_hs\_crm.contractor\_coordinator or sn\_ohs\_im.document\_writer

## Procedure

1.  Navigate to **All** &gt; **Health and Safety** &gt; **Health and Safety Workspace**.

2.  Open a contractor worker record to add the document to.

<table id="choicetable_v4f_5dw_bdc"><thead><tr><th align="left" id="d459755e77">

Option

</th><th align="left" id="d459755e80">

Steps

</th></tr></thead><tbody><tr><td id="d459755e86">

**From a contractor company record**

</td><td>

1.  Select the contractor management icon \(\[Omitted image "icon-contractor-mgmt.png"\] Alt text: Contractor management icon\) to open the **Contractor Management** tab.
2.  In the **Lists** tab, select **Contractor companies** and then **All**.
3.  Open the company that the worker belongs to.
4.  In the **Workers** tab, select the worker from the list to add the document to.


</td></tr><tr><td id="d459755e131">

**From Health and Safety user profile list**

</td><td>

1.  Select the configuration icon \(\[Omitted image "icon-config.png"\] Alt text: Configuration icon\).
2.  In the **Lists** tab, select **Health and safety profiles** and then **All**.
3.  From the list, select the worker from the list to add the document to.


</td></tr></tbody>
</table>3.  In the **Documents** tab, select **New**.

4.  On the form, fill in the fields.

    For information on form field descriptions, see [Health and Safety document version form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/health-and-safety-core/hs-document-form.md).

5.  Select **Save**.


## Result

-   The document is listed in the **Documents** tab of the contractor worker record.
-   The document is also listed in the **Health and Safety document library** list under **Configuration** and is saved in the Health and Safety document \[sn\_ohs\_im\_document\_v2\] table.

