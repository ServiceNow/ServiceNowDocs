---
title: Shell script options
description: The SSHCommand probe supports the following scripting options in the ECC queue name field.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/discovery/r\_ShellScriptOptions.html
release: brazil
product: Discovery
classification: discovery
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [SSHCommand probe, List of Discovery probes, Discovery probes and sensors, Using Discovery, Discovery, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Shell script options

The SSHCommand probe supports the following scripting options in the ECC queue name field.

|Summary|Syntax|Description|
|-------|------|-----------|
|Variable|$\{variable\}|Replaces the token with the value of the variable. For example, $\{catalina\_home\} specifies the installation location of a Tomcat server.|
|Include File|$\{File:file\_name.sh\}|Treats the contents of the specified file as a shell script. For example, $\{File:findcat.sh\} runs the findcat shell script.|

**Parent Topic:**[SSHCommand probe](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/c_SSHCommandProbe.md)

