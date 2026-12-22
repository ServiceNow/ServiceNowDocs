---
title: Resolve an incomplete remote record producer revision
description: Fix a remote record producer revision that your instance couldn't build completely, so that you can activate it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/service-exchange/resolve-incomplete-record-revision.html
release: brazil
product: Service Exchange
classification: service-exchange
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 1
breadcrumb: [Activate a remote record producer, Configure for consumers, Service Exchange for Consumers, Service Exchange]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Resolve an incomplete remote record producer revision

Fix a remote record producer revision that your instance couldn't build completely, so that you can activate it.

## Before you begin

Role required: admin

## About this task

When your provider publishes a new revision, your instance builds its components, such as variables, choices, catalog UI policies, and client scripts. If a business rule or data policy on your instance cancels the creation of a component, the revision is built without it.

## Procedure

1.  Navigate to **All** &gt; **Service Exchange Consumer** &gt; **Provider Connection**.

2.  Select the number link to open the provider connection record.

3.  In the **Remote record producers** related list, open the remote record producer.

    The form displays a message that some components couldn't be created, with a issue number and link to the record.

4.  Select the link and review the error.

    The error names the business rule or data policy that cancelled the creation of the component.

5.  Select how to resolve the issue.

<table id="choicetable_ulx_bqy_mlc"><thead><tr><th align="left" id="d24776e109">

Option

</th><th align="left" id="d24776e112">

Steps

</th></tr></thead><tbody><tr><td id="d24776e118">

**Rebuild the revision with all components**

</td><td>

1.  Update or deactivate the business rule or data policy so that it allows the insert.
2.  Select **Force Refresh** on the remote record producer form.
3.  Open the remote record producer again. If the build is complete, the message no longer appears and the issue is resolved automatically.
4.  Select **Activate**.


</td></tr><tr><td id="d24776e148">

**Activate the revision without the missing components**

</td><td>

1.  Resolve the issue manually.
2.  Open the remote record producer and select **Activate**.
 **Note:** If you select Force Refresh later and a component still can't be created, a new issue is raised

</td></tr></tbody>
</table>
## Result

The new revision is active and the previous revision moves to the Inactive state.

