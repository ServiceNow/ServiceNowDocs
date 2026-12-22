---
title: Consumer Service Portal properties
description: Properties that system administrators can set to limit registered products, new cases, comments, and attachments per consumer.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/consumer-service-portal-properties.html
release: brazil
topic_type: reference
last_updated: "2026-12-04"
reading_time_minutes: 1
breadcrumb: [Portal reference, Reference, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Consumer Service Portal properties

Properties that system administrators can set to limit registered products, new cases, comments, and attachments per consumer.

<table id="table_jzs_2kx_kt"><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

sn\_customerservice.consumer\_max\_attachments\_per\_record

</td><td>

Maximum consumer attachable items per record.-   **Type**: integer
-   **Default value**: 5
-   **Location**: **Customer Service** &gt; **Administration** &gt; **Properties**

</td></tr><tr><td>

sn\_customerservice.consumer\_max\_new\_cases\_daily

</td><td>

Maximum new cases that a consumer can create per day. -   **Type**: integer
-   **Default value**: 10
-   **Location**: **Customer Service** &gt; **Administration** &gt; **Properties**

</td></tr><tr><td>

sn\_customerservice.consumer\_max\_comments\_per\_case\_daily

</td><td>

Maximum comments that a consumer can post per day on a case.-   **Type**: integer
-   **Default value**: 25
-   **Location**: **Customer Service** &gt; **Administration** &gt; **Properties**

</td></tr><tr><td>

sn\_customerservice.consumer\_max\_products

</td><td>

Maximum registered products per consumer. -   **Type**: integer
-   **Default value**: 25
-   **Location**: **Customer Service** &gt; **Administration** &gt; **Properties**

</td></tr><tr><td>

sn\_customerservice.create\_case.description.enable\_html\_editor

</td><td>

Enable the flag to add description using the HTML editor on the Create Case form page. -   **Type**: boolean
-   **Default value**: True for new customers and False for upgrade customers.
-   **Location**: **Customer Service** &gt; **Administration** &gt; **Properties**

</td></tr></tbody>
</table>**Related topics**  


[Properties installed with Customer Service Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/r_PropInstallWcustServ.md)

[Setup the Customer and Consumer Service Portals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/customer-self-service-and-omnichannel-engagement/customize-csp-csm-portals.md)

