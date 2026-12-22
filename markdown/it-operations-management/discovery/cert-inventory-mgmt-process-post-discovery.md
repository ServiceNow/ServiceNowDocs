---
title: Post-discovery phase
description: Following the discovery phase, the system manages TLS certificates, offering flexibility for both manual and automated request options, catering to various certificate-related tasks and processes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery/cert-inventory-mgmt-process-post-discovery.html
release: australia
product: Discovery
classification: discovery
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Process flow, Explore, Certificate Inventory and Management, ITOM Visibility, IT Operations Management]
---

# Post-discovery phase

Following the discovery phase, the system manages TLS certificates, offering flexibility for both manual and automated request options, catering to various certificate-related tasks and processes.

The TLS certificate chains, signed by the certificate authority and root, populate the Unique Certificate \[cmdb\_ci\_certificate\] and Installed Certificate \[sn\_disco\_certmgmt\_cmdb\_installed\_certificate\] tables. Three scheduled jobs then run daily to manage certificate tasks, clean up old records, and remove obsolete certificates.

|Job|Description|Controlling property and default|
|---|-----------|--------------------------------|
|Certificate task and incident creator|Reviews the Unique Certificate \[cmdb\_ci\_certificate\] table for expiring and expired certificates. Creates and assigns certificate tasks and incidents.|**glide.discovery.certs.days\_before\_expiration\_to\_create\_renewal\_task**; default: `60` days|
|Certificate table cleaner|Removes old records from the Discovered Certificate \[sn\_disco\_certmgmt\_certificate\_history\] and Installed Certificate \[sn\_disco\_certmgmt\_cmdb\_installed\_certificate\] tables.|Discovered Certificate: records older than `30` days. Installed Certificate: records older than `90` days.|
|Obsolete certificate task remover|Scans for certificates expired or archived for more than six months. If a replacement certificate exists, removes outstanding tasks for obsolete certificates. The same period applies to certificate tasks in the **failed** state.| |

You can request new certificates and renew existing ones manually. For more information, see [Manual flow for certificate requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/manual-cert-requests.md).

In Version 1.3.8, the capability to automate requests for new certificates, renewals, or revoking certificates was introduced. For more information, see [Automated certificate management for TLS certificates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/automated-cert-requests.md).

**Note:** You can configure Certificate Inventory and Management behavior using specific certificate properties. For more information, see [Discovery properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/r_DiscoveryProperties.md) and [System properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/r_AvailableSystemProperties.md).

