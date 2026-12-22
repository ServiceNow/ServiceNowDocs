---
title: CSDM implementation stage — Fly
description: When you reach the Fly stage, you have accomplished all or most of the process of implementing the CSDM framework. The fly stage completes the process.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/common-service-data-model-csdm/csdm-implement-fly-stage.html
release: brazil
product: Common Service Data Model \(CSDM\)
classification: common-service-data-model-csdm
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Implement, Common Service Data Model \(CSDM\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# CSDM implementation stage — Fly

When you reach the Fly stage, you have accomplished all or most of the process of implementing the CSDM framework. The fly stage completes the process.

## Benefits of the operations that you perform in the Fly stage

-   **The Fly stage is a foundation for using APM capabilities**

    You can use Application Portfolio Management \(APM\) capabilities to rationalize your business applications. Ask questions such as the following:

    -   Are you spending too much on your business capabilities?
    -   Are you spending too little on your business capabilities?
    -   Should you increase the amount you spend on emerging business capabilities?
-   **The Fly stage is a foundation for using APM with Service Portfolio Management capabilities**

    You can use APM with Service Portfolio Management capabilities to rationalize your business services and related offerings. Ask questions such as the following:

    -   Are you spending too much or too little on services?
    -   Are you spending too little or too little on services?
    -   Are they the appropriate services compared to emerging capabilities?
-   **The Fly stage is a foundation for using ITSM capabilities**

    Use a request catalog to relate a service offering to a catalog item. You can also enhance the request workflow to automatically populate the “Subscribe by” table. Service catalogs are described in detail in [Service Catalog](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/service-catalog/service-catalog.md).

    **Note:** The request catalog is not a CMDB table.

-   **The Fly stage can hep you to manage business services**

    If your environment has a combination of CIs from each of the CSDM domains, this stage provides away to manage business services.

-   **The Fly stage is a way to identify the types of data that may be contained in or used by your business applications**

    The information object table helps you see what's in your information portfolio.


## Tables that you work on during the Fly stage

You reach the fly stage after you have accomplished all or most of the earlier stages.

\[Omitted image "implementation-stage-fly.png"\] Alt text: Tables that you work on during the Fly stage.

**Note:** Some of the classes that you implement in this stage are logical CIs. Logical CIs aren’t created through Discovery, so their **Model ID** values might not refer to product model \(application model, service model, or software model\) records. To help you to migrate to a product-centric management paradigm, each instance of a logical CI should be associated with a product model. See [Auto-generate product models for logical CIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/common-service-data-model-csdm/csdm-auto-create-prod-model-for-ci.md).

The fly stage completes the remaining aspects of CSDM framework:

-   **Business capability \[cmdb\_ci\_business\_capability\] table**

    A business capability is a high-level capability that supports a business model or fulfills a mission for your organization.

-   **Information object \[cmdb\_ci\_information\_object\] table**

    You capture asset information as information objects. You can connect the information objects to your business applications to create an application portfolio that you can use at any time.

    You can use the Information Object table to identify the types of data that a business application uses, including highly sensitive data such as:

    -   Personally Identifiable Information \(PII\)
    -   Payment Card Industry Data Security Standard \(PCI DSS\) data
    -   Health Insurance Portability and Accountability Act \(HIPAA\) data
    Information objects are part of the information portfolio. The information portfolio links to the following data:

    -   Data Domains: Total number of records in the Data Domain\[sn\_apm\_data\_domain\]. table
    -   Information Objects: Total number of records in the Information Object \[cmdb\_ci\_information\_object\] table.
    -   Database Instances: Total number of records in the Database Instance \[cmdb\_ci\_db\_instance\] table.
    -   Database Catalogs: Total number of records in the Database Catalog \[cmdb\_ci\_db\_catalog\] table.
    **Important:** You might implement the Information object \[cmdb\_ci\_information\_object\] table as part of an earlier stage. Your business requirements determine the right stage for implementing the table.

-   **Request catalog**

    Users request services through the request catalog. The request catalog is not a CMDB table. Catalogs are described in detail in [Service Catalog](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/service-catalog/service-catalog.md).

-   **The fly stage includes these components:**
    -   Business service portfolio \[service\_portfolio\] table
    -   Business service \[cmdb\_ci\_service\_business\] table; \(service classified as a "business service"\)
    -   Business service offering \[service\_offering\] table; \(service offering classified as a "business service"\)

**Parent Topic:**[Implementing the CSDM framework in stages](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/common-service-data-model-csdm/csdm-implementation-stages.md)

