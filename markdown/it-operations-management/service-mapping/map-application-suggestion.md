---
title: Map service instances based on Automated Service Suggestions
description: Map a new service instance based on automatically generated suggestions. Use the Automated Service Suggestions or Service Fingerprints features to create a new service instance or add to an existing service in a few clicks.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/it-operations-management/service-mapping/map-application-suggestion.html
release: zurich
product: Service Mapping
classification: service-mapping
topic_type: task
last_updated: "2026-10-23"
reading_time_minutes: 3
breadcrumb: [Using Service Mapping, Service Mapping, ITOM Visibility, IT Operations Management]
---

# Map service instances based on Automated Service Suggestions

Map a new service instance based on automatically generated suggestions. Use the Automated Service Suggestions or Service Fingerprints features to create a new service instance or add to an existing service in a few clicks.

## Before you begin

-   Service Mapping Plus must be installed. For more information, see [Install Service Mapping Plus](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-operations-management/service-mapping/install-service-mapping-plus.md).
-   Confirm that the application is ready to discover and map service instances. See [Application service readiness dashboard in configurable workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-operations-management/service-mapping/readiness-dashboard-ml.md).
-   In domain-separated environments, switch to a leaf domain before you map a service instance. A leaf domain is a child domain of the lowest level, meaning it does not have any child domains itself.

Role required: service\_mapping\_admin

## About this task

Along with automatically generated suggestions, you can identify and choose a service instance by using Service Fingerprints suggestions. These suggestions include information about the components in the application service candidates. For more information, see [Automated Service Suggestions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-operations-management/service-mapping/auto-serv-suggest.md).

After discovery finishes, application service candidates can take time to appear in the list, depending on how much data was discovered.

## Procedure

1.  Navigate to **Workspaces** &gt; **Service Mapping**

2.  Select **ML powered candidates**.

    **Note:** Starting with Service Mapping Plus version 1.16.3, the filtering process has been updated to include only the most relevant candidates, excluding any ignored or irrelevant ones. This enhancement requires the installation of ITOM Content Service.

    If the list is empty or doesn't show a candidate that you expect, see [Application service candidates not appearing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-operations-management/service-mapping/application-service-candidates-not-appearing.md).

3.  Select a service instance either based on candidate suggestions or identify services with desired component.

<table id="sm-auto-sug"><thead><tr><th align="left" id="d545260e203">

Search method

</th><th align="left" id="d545260e206">

Actions

</th></tr></thead><tbody><tr><td id="d545260e212">

**Select from candidates based on a desired component**

</td><td>

1.  Select the Service Fingerprints tab.
2.  Review the list of Service Fingerprints suggestions that include components.
3.  Select your preferred application service candidate.


</td></tr><tr><td id="d545260e239">

**Select the candidate using basic details**

</td><td>

1.  Select the **Application Service Suggestions** tab.
2.  Review the list of suggested service instances.
3.  Select your preferred candidate.


</td></tr></tbody>
</table>4.  Preview the map.

    1.  Select **Preview map**.

    2.  Review the components of the proposed service map.

        **Note:** This preview map might appear different from the candidate because it doesn’t show absent connections. For more information, see the [Automated Service Suggestions Troubleshooting \[KB1205971\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB1205971) article in the ServiceNow Support Knowledge Base.

    3.  Select **List navigation** to return to the candidate list.

5.  Select **Map application service**.

6.  Either create a new service instance with the suggested candidate or add the suggested candidate to an existing service instance.

<table id="choicetable_mwr_xjr_ycc"><thead><tr><th align="left" id="d545260e343">

Action

</th><th align="left" id="d545260e346">

Steps

</th></tr></thead><tbody><tr><td id="d545260e352">

**Create a new application service**

</td><td>

1.  Select **Create new service**.
2.  On the form, fill in the fields. For more information, see [Map application service form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-operations-management/service-mapping/map-application-service-form.md).


</td></tr><tr><td id="d545260e380">

**Add a candidate to an existing service**

</td><td>

1.  Select **Add to existing service**.
2.  Begin entering the name of the existing service and select the desired service from the list.


</td></tr></tbody>
</table>7.  To create a new service, select **Create new service**. On the Map application service form, fill in the fields. For a description of each field, see [Map application service form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-operations-management/service-mapping/map-application-service-form.md).

    To add the suggested candidate to an existing service instance, select **Add to existing service**. Start typing the name of an existing service and select the desired service from the list.

8.  Select **Map service**.

9.  Select **View map** to view the new or modified service instance.


**Parent Topic:**[Using Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-operations-management/service-mapping/using-service-mapping.md)

**Related topics**  


[Automated Service Suggestions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-operations-management/service-mapping/auto-serv-suggest.md)

