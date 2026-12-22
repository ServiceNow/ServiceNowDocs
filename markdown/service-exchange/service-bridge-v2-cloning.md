---
title: Cloning instances with Service Exchange
description: Cloning an instance with the default system clone profile keeps the target instance's existing Service Exchange data and copies none from the source instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/service-exchange/service-bridge-v2-cloning.html
release: brazil
product: Service Exchange
classification: service-exchange
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Reference, Service Exchange]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Cloning instances with Service Exchange

Cloning an instance with the default system clone profile keeps the target instance's existing Service Exchange data and copies none from the source instance.

By default, the system clone profile includes every Service Exchange table in both the Preservers and Exclusions lists. When you clone an instance using the default profile, the target instance keeps its existing Service Exchange records, and the clone copies none of these records from the source instance.

**Note:**

-   Starting with Service Exchange version 2.4.10, you don't need to remove the Remote Process Sync Disable Records cleanup script from the Cleanup Scripts related list.
-   After a clone, reestablish the connection and activate the capture definitions. See [Reestablish connection after a clone for a provider](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/service-exchange/service-bridge-v2-cloning-instances.md) and [Reestablish connection after a clone for a consumer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/service-exchange/service-bridge-v2-cloning-instances-con.md).

## Service Exchange tables to preserve and exclude

The following scenarios describe how clone operations affect table data based on table configuration in the preservers and the exclusions tables list.

|Preservers tables|Exclusions tables|Result on target instance|
|-----------------|-----------------|-------------------------|
|Included|Included|Target table retains existing data. The system preserves existing records and copies no records from the source.|
|Included|Not included|Target table retains existing records and receives additional records from the source table. The system does not overwrite existing records.|
|Not included|Included|Target table is empty after the clone. The system discards existing target records and copies no records from the source.|
|Not included|Not included|Target table contains only source table data. The system replaces all pre-existing target records with records from the source.|

Remote record producer tables extend the Catalog Item Producer \[sc\_cat\_item\_producer\] table, which extends the Catalog Item \[sc\_cat\_item\] table. Preserve the parent tables along with the remote record producer tables so that remote record producer records stay complete after a clone.

The following scenarios describe how clone operations affect table data based on table configuration in the Clone profile preservers list and the Exclude tables list.

The following example shows how the default profile handles Service Exchange tables:

**sn\_sb\_service\_bridge\_settings** \(included in both lists\): The system preserves connection settings you configured on the target instance after the clone. Settings from the source instance do not overwrite them.

**Parent Topic:**[Service Exchange reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/service-exchange/service-bridge-v2-reference.md)

