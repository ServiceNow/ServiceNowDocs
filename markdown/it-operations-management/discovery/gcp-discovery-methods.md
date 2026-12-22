---
title: GCP discovery solutions comparison
description: ITOM Visibility applications discover a variety of Google Cloud Platform \(GCP\) resources and populate the relevant configuration item \(CI\) classes in the Configuration Management Database \(CMDB\) with their attributes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery/gcp-discovery-methods.html
release: australia
product: Discovery
classification: discovery
topic_type: reference
last_updated: "2026-11-29"
reading_time_minutes: 5
keywords: [Patterns, Google Cloud, Cloud, Discovery, Visibility, CMDB]
breadcrumb: [Cloud discovery solutions comparison, Discovery for cloud environment, Discovery, ITOM Visibility, IT Operations Management]
---

# GCP discovery solutions comparison

ITOM Visibility applications discover a variety of Google Cloud Platform \(GCP\) resources and populate the relevant configuration item \(CI\) classes in the Configuration Management Database \(CMDB\) with their attributes.

## ITOM Visibility solutions

ITOM Visibility can offer you comprehensive visibility into your organization's cloud infrastructure. Each application offers unique strengths and capabilities, and by comparing them you can gain holistic insights on their capabilities and benefits.

<table id="table_sld_tvh_hfc"><thead><tr><th>

ITOM Visibility solution

</th><th>

Overview

</th><th>

Configuration

</th></tr></thead><tbody><tr><td>

Discovery and Service Mapping Patterns and Visibility Content

</td><td>

[Discovery patterns used by ITOM Visibility](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/c_MappingPatternsCustomization.md)

</td><td>

-   You must update your store apps to the latest release version.
-   You must provide ITOM Visibility with access permissions. For more information, see [Set up Google Cloud Platform service accounts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/set-up-gcp-service-accounts.md)

</td></tr><tr><td>

Service Graph Connector for GCP

</td><td>

[Service Graph Connector for GCP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/servicenow-platform/sgc-cmdb-integration-gcp.md)

</td><td>

[Configure Service Graph Connector for GCP using the guided setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/servicenow-platform/sgc-config-gcp-integration.md)

</td></tr></tbody>
</table>**Note:**

The CI class, in most cases, is applicable to both solutions. If it's not applicable to one of the solutions, the solution is marked "N/A".

If an entry is marked with one asterisk, the resource type is supported by Patterns only by utilizing the **Google Asset inventory** pattern's inclusion list. For more information, see [Google Cloud Platform \(GCP\) resource inventory discovery with Patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/gcp-resource-inventory-discovery.md).

If an entry is marked with two asterisks, the resource type is supported by Service Graph Connectors only by utilizing the \[sn\_cmdb\_int\_util\_service\_graph\_resource\_inclusion\_whitelist\] table.

|Resource type|Supported by Cloud Discovery and Service Mapping Patterns|Supported by Cloud Service Graph Connectors|CI Class|
|-------------|---------------------------------------------------------|-------------------------------------------|--------|
|admissionregistration.k8s.io/MutatingWebhookConfiguration|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|admissionregistration.k8s.io/ValidatingWebhookConfiguration|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|alloydb.googleapis.com/Cluster|Yes|No|cmdb\_ci\_cloud\_db\_cluster|
|apigateway.googleapis.com/Api|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|apigateway.googleapis.com/ApiConfig|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|apigee.googleapis.com/Instance|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|apigee.googleapis.com/Organization|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|apikeys.googleapis.com/Key|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|appengine.googleapis.com/Application|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|apps.k8s.io/DaemonSet|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|apps.k8s.io/Deployment|No|Yes|cmdb\_ci\_kubernetes\_deployment|
|apps.k8s.io/ReplicaSet|No|Yes|cmdb\_ci\_kubernetes\_replicaset|
|apps.k8s.io/StatefulSet|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|artifactregistry.googleapis.com/DockerImage|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|artifactregistry.googleapis.com/Repository|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|bigquery.googleapis.com/bigquery-public-data/datasets|Yes|No|cmdb\_ci\_cloud\_public\_database|
|bigquery.googleapis.com/bigquery-public-data/datasets/tables|Yes|No|cmdb\_ci\_database|
|bigquery.googleapis.com/Dataset|Yes|N/A|cmdb\_ci\_cloud\_database|
|bigquery.googleapis.com/Dataset|N/A|Yes\*\*|cmdb\_ci\_cmp\_resource|
|bigquery.googleapis.com/Table|Yes|No|cmdb\_ci\_database|
|bigtableadmin.googleapis.com/Cluster|Yes|No|cmdb\_ci\_cloud\_db\_cluster|
|bigtableadmin.googleapis.com/Instance|Yes|Yes|cmdb\_ci\_cloud\_database|
|bigtableadmin.googleapis.com/Table|Yes|No|cmdb\_ci\_database|
|cloudasset.googleapis.com/Feed|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|cloudbilling.googleapis.com/BillingAccount|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|cloudbilling.googleapis.com/ProjectBillingInfo|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|cloudfunctions.googleapis.com/CloudFunction|Yes|Yes|cmdb\_ci\_cloud\_function|
|cloudresourcemanager.googleapis.com/Folder|Yes|Yes|cmdb\_ci\_gcp\_folder|
|cloudresourcemanager.googleapis.com/Organization|Yes|Yes|cmdb\_ci\_cloud\_org|
|cloudresourcemanager.googleapis.com/Project|Yes|Yes|cmdb\_ci\_gcp\_project|
|cloudresourcemanager.googleapis.com/TagKey|Yes\*|Yes|cmdb\_ci\_cmp\_resource|
|cloudresourcemanager.googleapis.com/TagValue|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|compute.googleapis.com/Address|Yes|No|cmdb\_ci\_cloud\_public\_ipaddress|
|compute.googleapis.com/Autoscaler|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|compute.googleapis.com/BackendService|N/A|Yes|cmdb\_ci\_cloud\_load\_balancer|
|compute.googleapis.com/BackendService|Yes|N/A|cmdb\_ci\_lb\_service|
|compute.googleapis.com/Disk|Yes|Yes|cmdb\_ci\_storage\_volume|
|compute.googleapis.com/DiskTypes|Yes|No|cmdb\_ci\_disk\_type|
|compute.googleapis.com/Firewall|N/A|Yes|cmdb\_ci\_compute\_security\_group|
|compute.googleapis.com/Firewall|Yes|Yes|cmdb\_ci\_network\_acl\_rule|
|compute.googleapis.com/ForwardingRule|Yes|Yes|cmdb\_ci\_lb\_service|
|compute.googleapis.com/HttpHealthCheck|Yes|Yes|cmdb\_ci\_lb\_health\_service|
|compute.googleapis.com/Image|Yes|No|cmdb\_ci\_os\_template|
|compute.googleapis.com/Instance|Yes|N/A|cmdb\_ci\_lb\_pool\_member|
|compute.googleapis.com/Instance|N/A|Yes|cmdb\_ci\_server|
|compute.googleapis.com/Instance|Yes|Yes|cmdb\_ci\_vm\_instance|
|compute.googleapis.com/Instance/networkInterfaces|Yes|No|cmdb\_ci\_endpoint\_vnic|
|compute.googleapis.com/Instance/networkInterfaces|Yes|Yes|cmdb\_ci\_nic|
|compute.googleapis.com/InstanceGroup|Yes|N/A|cmdb\_ci\_lb\_pool|
|compute.googleapis.com/InstanceGroup|N/A|Yes\*\*|cmdb\_ci\_cmp\_resource|
|compute.googleapis.com/InstanceGroupManager|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|compute.googleapis.com/InstanceSettings|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|compute.googleapis.com/InstanceTemplate|Yes|No|cmdb\_ci\_instance\_template|
|compute.googleapis.com/InstanceTemplate|No|Yes\*\*|cmdb\_ci\_cmp\_resource|
|compute.googleapis.com/MachineImage|No|Yes|cmdb\_ci\_os\_template|
|compute.googleapis.com/MachineTypes|Yes|No|cmdb\_ci\_cloud\_hardware\_type|
|compute.googleapis.com/MachineTypes|Yes|No|cmdb\_ci\_compute\_template|
|compute.googleapis.com/Network|Yes|Yes|cmdb\_ci\_network|
|compute.googleapis.com/NetworkEndpointGroup|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|compute.googleapis.com/Regions|Yes|No|cmdb\_ci\_google\_datacenter|
|compute.googleapis.com/ResourcePolicy|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|compute.googleapis.com/Router|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|compute.googleapis.com/Snapshot|Yes|Yes|cmdb\_ci\_storage\_vol\_snapshot|
|compute.googleapis.com/ssh|Yes|No|cmdb\_ci\_cloud\_key\_pair|
|compute.googleapis.com/SslCertificate|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|compute.googleapis.com/Subnetwork|Yes|Yes|cmdb\_ci\_cloud\_subnet|
|compute.googleapis.com/TargetHttpProxy|Yes|N/A|cmdb\_ci\_lb\_service|
|compute.googleapis.com/TargetHttpProxy|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|compute.googleapis.com/TargetPool|Yes|N/A|cmdb\_ci\_cloud\_load\_balancer|
|compute.googleapis.com/TargetPool|N/A|Yes|cmdb\_ci\_lb\_pool|
|compute.googleapis.com/TargetSslProxy|Yes|No|cmdb\_ci\_lb\_service|
|compute.googleapis.com/TargetTcpProxy|Yes|No|cmdb\_ci\_lb\_service|
|compute.googleapis.com/UrlMap|Yes|N/A|cmdb\_ci\_cloud\_load\_balancer|
|compute.googleapis.com/UrlMap|N/A|Yes\*\*|cmdb\_ci\_cmp\_resource|
|compute.googleapis.com/zones|Yes|No|cmdb\_ci\_availability\_zone|
|container.googleapis.com/Cluster|Yes|Yes|cmdb\_ci\_kubernetes\_cluster|
|container.googleapis.com/NodePool|No|Yes|cmdb\_ci\_kubernetes\_node\_pool|
|containerregistry.googleapis.com/Image|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|dataplex.googleapis.com/EntryGroup|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|firebase.googleapis.com/FirebaseProject|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|firebasedatabase.googleapis.com/instances|Yes|No|cmdb\_ci\_cloud\_database|
|firebaserules.googleapis.com/Release|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|firebaserules.googleapis.com/Ruleset|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|firestore.googleapis.com/Database|Yes|Yes|cmdb\_ci\_cloud\_database|
|iam.googleapis.com/Role|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|iam.googleapis.com/ServiceAccount|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|iam.googleapis.com/ServiceAccountKey|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|integrations.googleapis.com/Integration|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|integrations.googleapis.com/IntegrationVersion|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|k8s.io/Endpoints|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|k8s.io/Namespace|No|Yes|cmdb\_ci\_kubernetes\_namespace|
|k8s.io/Node|No|Yes|cmdb\_ci\_kubernetes\_node|
|k8s.io/PersistentVolume|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|k8s.io/PersistentVolumeClaim|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|k8s.io/Pod|No|Yes|cmdb\_ci\_docker\_container|
|k8s.io/Pod|N/A|Yes|cmdb\_ci\_docker\_image|
|k8s.io/Pod|N/A|Yes|cmdb\_ci\_kubernetes\_pod|
|k8s.io/Pod|N/A|Yes|cmdb\_ci\_kubernetes\_volume|
|k8s.io/ResourceQuota|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|k8s.io/Service|No|Yes|cmdb\_ci\_kubernetes\_service|
|k8s.io/ServiceAccount|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|labels|Yes|No|cmdb\_key\_value|
|logging.googleapis.com/LogBucket|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|logging.googleapis.com/LogMetric|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|logging.googleapis.com/LogSink|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|logging.googleapis.com/RecentQuery|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|memcache.googleapis.com/Instance|Yes|Yes|cmdb\_ci\_cloud\_database|
|monitoring.googleapis.com/AlertPolicy|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|monitoring.googleapis.com/Dashboard|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|monitoring.googleapis.com/NotificationChannel|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|networkmanagement.googleapis.com/ConnectivityTest|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|orgpolicy.googleapis.com/Policy|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|policy.k8s.io/PodDisruptionBudget|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|pubsub.googleapis.com/Subscription|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|pubsub.googleapis.com/Topic|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|rbac.authorization.k8s.io/ClusterRole|No|Yes|cmdb\_ci\_kubernetes\_cluster\_role|
|rbac.authorization.k8s.io/ClusterRoleBinding|No|Yes|cmdb\_ci\_kubernetes\_cluster\_role\_binding|
|rbac.authorization.k8s.io/Role|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|rbac.authorization.k8s.io/RoleBinding|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|redis.googleapis.com/clusters|Yes|No|cmdb\_ci\_cloud\_db\_cluster|
|redis.googleapis.com/Instance|No|Yes|cmdb\_ci\_cloud\_database|
|run.googleapis.com/Revision|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|run.googleapis.com/Service|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|servicedirectory.googleapis.com/Endpoint|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|servicedirectory.googleapis.com/Namespace|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|servicedirectory.googleapis.com/Service|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|servicemanagement.googleapis.com/ManagedService|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|servicenetworking.googleapis.com/Connection|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|serviceusage.googleapis.com/Service|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|spanner.googleapis.com/Database|Yes|No|cmdb\_ci\_database|
|spanner.googleapis.com/Instance|Yes|Yes|cmdb\_ci\_cloud\_database|
|sqladmin.googleapis.com/Backup|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|sqladmin.googleapis.com/BackupRun|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|
|sqladmin.googleapis.com/Instance|Yes|Yes|cmdb\_ci\_cloud\_database|
|sqladmin.googleapis.com/Instances/databases|Yes|No|cmdb\_ci\_database|
|storage.googleapis.com/Bucket|N/A|Yes|cmdb\_ci\_cloud\_object\_storage|
|storage.googleapis.com/Bucket|Yes\*|N/A|cmdb\_ci\_cmp\_resource|
|storage.k8s.io/StorageClass|Yes\*|Yes\*\*|cmdb\_ci\_cmp\_resource|

\* These resource types are supported in Patterns only by utilizing the **Google Asset inventory** pattern's inclusion list. For more information, see [Google Cloud Platform \(GCP\) resource inventory discovery with Patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/gcp-resource-inventory-discovery.md).

\*\* These resource types are supported in Service Graph Connectors only by utilizing the \[sn\_cmdb\_int\_util\_service\_graph\_resource\_inclusion\_whitelist\] table.

**Parent Topic:**[Cloud discovery solutions comparison](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/cloud-discovery-methods-comparison.md)

