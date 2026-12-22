---
title: Connect to a target instance
description: Create a connection to another instance so that you can push datasets to it from AI Data Kit.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/now-assist-data-kit/connect-target-instance.html
release: australia
product: Now Assist Data Kit
classification: now-assist-data-kit
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 1
keywords: [push to instance, target instance, connection and credential alias, Now Assist Data Kit]
breadcrumb: [Configuring AI Data Kit, AI Data Kit, Enable AI experiences]
---

# Connect to a target instance

Create a connection to another instance so that you can push datasets to it from AI Data Kit.

## Before you begin

Integration Hub must be active on this instance.

The target instance must have AI Data Kit version 9.2 installed, and a user with at least the sn\_data\_kit.admin role.

Role required: admin

## About this task

AI Data Kit uses the DataKit remote connections connection and credential alias to reach other instances. Each connection that you add to the alias is a target instance that you can push datasets to.

The connection signs in to the target instance with the user name and password of the user on the target instance.

## Procedure

1.  Navigate to **All** &gt; **Connections &amp; Credentials** &gt; **Connection &amp; Credential Aliases**.

2.  Open the DataKit remote connections alias.

3.  In the **Connections** related list, select **New**.

4.  Fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Name of the target instance. The name appears with the URL in the **Push to instance** list.|
    |Credential|Credential with the user name and password of the user on the target instance.|
    |Connection URL|URL of the target instance.|

5.  Select **Submit**.


## What to do next

To add more target instances, repeat these steps for each one. To push a dataset, see [Push a dataset to another instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/now-assist-data-kit/push-dataset-instance.md).

