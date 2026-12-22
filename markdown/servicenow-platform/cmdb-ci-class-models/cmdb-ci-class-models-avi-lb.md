---
title: Avi load balancer extension classes
description: The CMDB CI Class Models app adds or updates classes for the Avi load balancer.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/cmdb-ci-class-models/cmdb-ci-class-models-avi-lb.html
release: brazil
product: CMDB CI Class Models
classification: cmdb-ci-class-models
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [CMDB CI class models, CMDB hierarchy, Explore, Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Avi load balancer extension classes

The CMDB CI Class Models app adds or updates classes for the Avi load balancer.

CMDB CI Class Models is a ServiceNow Store app that adds class models that extend the CMDB class hierarchy. The new or updated classes include class descriptions, identification rules, identifier entries, and, if applicable, dependent relationships. You can use the added classes just like any other CMDB class. Applications such as Discovery and Service Mapping Patterns can use the class extensions to populate CIs and discover technologies and software.

See the release notes for all CMDB CI class models.

## Request apps on the Store

Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

## Avi load balancer

The Avi Vantage platform is built on software-defined principles, enabling a next-generation architecture to deliver the flexibility and simplicity expected by IT and lines of business. The Avi Vantage platform architecture separates the data and control planes to deliver application services beyond load balancing, such as application analytics, predictive autoscaling, micro-segmentation, and self-service for app owners in on-premises or cloud environments. The platform provides a centrally managed, dynamic pool of load balancing resources on commodity x86 servers, virtual machines, or containers, to deliver granular services close to individual applications. Providing these services allows network services to scale near infinitely without the added complexity of managing hundreds of disparate appliances.

Discovery uses the [Avi Vantage load balancer discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/avi-load-balancer-discovery.md) pattern to find Avi load balancer resources.

\[Omitted image "cmdb-ci-class-model-AVI-jun20.png"\] Alt text: Avi load balancer extension classes integrated with the CMDB class hierarchy.

## Classes

This section lists the classes that the CMDB CI Class Models app adds or updates. CMDB CI Class Models: Release 1.6.0 adds the following classes for the Avi load balancer. For the list of classes in the base system, including classes that this app might extend, see [CMDB tables descriptions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/configuration-management-database-cmdb/cmdb-tables-details.md).

<table id="table_x53_n4v_phb"><thead><tr><th>

Class

</th><th>

Extends

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Avi Controller\[cmdb\_ci\_avi\_controller\]

</td><td>

Virtual Machine Object\[cmdb\_ci\_vm\_object\]

</td><td>

Avi Controller is a single point of management and control that is the 'brain' of the entire Avi Vantage system, and typically deployed as a redundant three-node cluster.

</td></tr><tr><td>

Avi Controller Cluster\[cmdb\_ci\_avi\_controller\_cluster\]

</td><td>

Virtual Machine Object\[cmdb\_ci\_vm\_object\]

</td><td>

Avi Controller cluster uses big data analytics to analyze the data and present actionable insights to administrators on intuitive dashboards on the Avi Admin Console.

</td></tr><tr><td>

Avi Service Engine\[cmdb\_ci\_avi\_service\_engine\]

</td><td>

Virtual Machine Object\[cmdb\_ci\_vm\_object\]

</td><td>

Avi Service Engines \(SEs\) handle all data plane operations within Avi Vantage by receiving and executing instructions from the Avi Controller.

</td></tr></tbody>
</table>## Class columns

CMDB CI Class Models: Release 1.6.0 adds the following column to the respective class.

|Added column|Description|
|------------|-----------|
|version|The version of the Avi Service Engine resource.|

**Related topics**  


[CMDB schema model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/configuration-management-database-cmdb/c_ConfigurationManagementDatabase.md)

