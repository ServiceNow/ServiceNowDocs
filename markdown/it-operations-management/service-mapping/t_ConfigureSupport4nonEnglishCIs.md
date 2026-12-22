---
title: Configure support for Windows servers with non-English OS
description: You can configure your ServiceNow AI Platform to support Windows servers that use non-English Windows operating system \(OS\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/service-mapping/t\_ConfigureSupport4nonEnglishCIs.html
release: brazil
product: Service Mapping
classification: service-mapping
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Advanced Service Mapping configuration, Configuring Service Mapping, Service Mapping, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure support for Windows servers with non-English OS

You can configure your ServiceNow AI Platform to support Windows servers that use non-English Windows operating system \(OS\).

## Before you begin

You can perform this procedure only on the MID Servers that serve locations using non-English operating system. Alternatively, you can perform this configuration on all MID Servers in one go, even MID Servers that are used for locations using English operating systems.

Role required: mid\_server

## About this task

If your organization does not deploy Service Mapping, this configuration is not necessary.

Sometimes organizations choose to use operating systems in local languages. While having a localized operating system \(OS\) may be user-friendly, it poses a problem when it comes to automatically discovering Windows servers running the localized OS. During the discovery and mapping process Service Mapping sends discovery commands to Windows servers on your infrastructure via a MID Server. If a Windows server returns a message in a language other than English, Service Mapping does not recognize it as a valid response and the interaction fails.

If your organization uses non-English operating system for some of the Windows servers, perform this procedure. It ensures that Service Mapping can access all Windows servers, not exclusively those using the English operating system. The MID Server sits between Service Mapping and Windows servers. This configuration enables it to recognize a non-English response from a Windows server and change the CI operating system language to English.

This configuration affects only the user for which you perform this procedure.

## Procedure

1.  Navigate to **All** &gt; **MID Servers** &gt; **Properties** in the **Modules** pane.

2.  Click **New**.

3.  In the **Name** field, enter `mid.servicewatch.wmi.mui`.

4.  In the **Value** field, enter `true`.

5.  In the **MID server** field, select the server to which you want to apply this change.

    |Option|Action|
    |------|------|
    |**To apply the change to all MID Servers in your organization**|Leave the MID Server field blank.|
    |**To apply the change to a specific MID Server**|Select the relevant MID Server from the list.|

6.  Click **Submit**.


**Related topics**  


[Resolve pattern-related mapping errors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/service-mapping/t_TBSMapProcess.md)

[MID Server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/mid-server-landing.md)

