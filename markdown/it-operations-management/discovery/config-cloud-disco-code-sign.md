---
title: Configure Cloud Discovery for code-signed instances
description: Configure a system property to disable unsupported script tracking for Cloud Discovery operations on instances with code signing enabled.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/discovery/config-cloud-disco-code-sign.html
release: brazil
product: Discovery
classification: discovery
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [Discovery for cloud environment, Discovery, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure Cloud Discovery for code-signed instances

Configure a system property to disable unsupported script tracking for Cloud Discovery operations on instances with code signing enabled.

## Before you begin

Confirm the following:

-   You're using the Brazil version of the ServiceNow AI Platform.
-   You're using the following ServiceNow Store applications and versions:
    -   Discovery Admin Workspace v1.13.0.
    -   Visibility Content v6.13.10.
    -   Discovery and Service Mapping Patterns v1.30.2.
-   You have Code Signing enabled with the Circle of Trust established. For more information, see [Configuring Code Signing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/config-code-signing.md).

Role required: security\_admin

## About this task

The **com.glide.codesigning.tracking.unsupported\_script\_tracking.enabled** property controls script tracking for code signing on Cloud Discovery. When this property is set to **true** and code signing is enabled, ECC queue records inserted through unsupported scripts aren’t notarized, which causes Cloud Discovery operations to fail. Setting this property to **false** enables Cloud Discovery on code-signed instances.

## Procedure

1.  Navigate to **All** &gt; **System Properties** &gt; **All properties**.

2.  Search for the property **com.glide.codesigning.tracking.unsupported\_script\_tracking.enabled**

3.  Set the **Value** field to **true**.

4.  Select **Update**.

    Cloud Discovery is now configured to work with code signing. You can run Cloud Discovery on your code-signed instances.


**Related topics**  


[Discovery on Code Signing instances](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/code-sign-disco-probes.md)

[Code Signing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/code-signing-landing.md)

