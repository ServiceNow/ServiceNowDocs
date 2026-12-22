---
title: Map multiple service instances from a CSV file using classic Service Mapping
description: This method suits you if your organization has performed cross-organization mapping and analysis and collected some information about planned service instances. If so, you can organize the collected information in a specific order and save it as a CSV file. Service Mapping extracts information from this file and creates potential service instances referred to as service candidates.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/service-mapping/import-business-services-csv.html
release: australia
product: Service Mapping
classification: service-mapping
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 4
breadcrumb: [Service instance mapping using classic Service Mapping, Using Service Mapping, Service Mapping, ITOM Visibility, IT Operations Management]
---

# Map multiple service instances from a CSV file using classic Service Mapping

This method suits you if your organization has performed cross-organization mapping and analysis and collected some information about planned service instances. If so, you can organize the collected information in a specific order and save it as a CSV file. Service Mapping extracts information from this file and creates potential service instances referred to as service candidates.

## Before you begin

Perform the procedure described in [Prepare a CSV file for mapping your candidates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/prepare-csv-file.md).

Role required: service\_mapping\_admin

## About this task

You must have Service Mapping enabled to map or review service instances.

If necessary, you can import service candidates from multiple CSV files.

When reimporting service instance candidates, Service Mapping does not import candidates you chose to ignore earlier.

After Service Mapping discovers configuration items \(CIs\) belonging to your service instance for the first time, it then rediscovers CIs to find changes and updates. Create or modify discovery schedules to control how often Service Mapping rediscovers services or CIs.

## Procedure

1.  Navigate to **All** &gt; **Service Mapping** &gt; **Home**.

    The Home page displays only information on service instances that Service Mapping can discover or already discovered. The Home page does not display information on service instances that are created manually or using the API.

2.  Under the **Map** tile, select **Additional Options**.

3.  Select **Import Service Map List**.

    \[Omitted image "map-application-services-csv.png"\] Alt text: Map tile Additional Options.

4.  In the Import CSV file window, select **Choose file**.

5.  Navigate to the CSV file to use for the import and select **Open**.

6.  Select **Import**.

    The imported service instance candidates are added to the list of candidates.

7.  Check that the overall number of service candidates on the **Map** tile increased by the expected number.

8.  On the **Map** tile, select **Map Your Services** to create service instances from the candidates you imported from the CSV file.


## What to do next

-   Review the list of created service instances. If Service Mapping did not create some service instances during bulk mapping as you expected, create them manually as described in [Map a single service instance using classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/t_DefineNewBusinessService.md).
-   Fix service instances discovered with errors. For more information, see [Fix service instance errors in bulk](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/fix-bus-serv-errors-by-category.md).
-   Send service instances discovered without errors to their respective owners for approval. For more information, see [Send service maps for review](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/send-business-service-for-review.md).

-   **[Prepare a CSV file for mapping your candidates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/prepare-csv-file.md)**  
Organize information about potential service instances \(candidates\) in your organization and save it in a CSV file.

**Parent Topic:**[Service instance mapping using classic Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/c_DefineMapBusinessServices.md)

**Related topics**  


[Map multiple service instances suggested by classic Service Mapping]()

[Map service instances using tags with classic Service Mapping]()

[Map a single service instance using classic Service Mapping]()

[Fix service instance errors in bulk]()

[Fix errors in individual service maps]()

[Review and approval of service maps]()

[Fine-tune service instances]()

[Service instance completion]()

[Service instance analysis and maintenance using classic Service Mapping]()

