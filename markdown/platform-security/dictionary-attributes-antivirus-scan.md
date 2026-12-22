---
title: Understanding Dictionary attributes for Antivirus Scanning
description: Dictionary attributes alter the behavior of the table or element that the dictionary record describes. As an administrator, you can set the values of dictionary attributes to modify the behavior of the default Antivirus Scanning configuration.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/dictionary-attributes-antivirus-scan.html
release: brazil
topic_type: reference
last_updated: "2026-11-20"
reading_time_minutes: 1
breadcrumb: [Antivirus Scanning]
---

# Understanding Dictionary attributes for Antivirus Scanning

Dictionary attributes alter the behavior of the table or element that the dictionary record describes. As an administrator, you can set the values of dictionary attributes to modify the behavior of the default Antivirus Scanning configuration.

**Note:** These are dictionary attributes, not system properties. Set them on the dictionary record of the table.

|Name|Value|Target element|Description|
|----|-----|--------------|-----------|
|exclude\_from\_antivirus\_scan|true/false|any table|If true, file attachments on the table are excluded from the antivirus scan. See [Configuring Antivirus Scanning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/configure-antivirus-protection.md)|
|suppress\_antivirus\_email\_notification|true/false|any table|If true, stops sending Platform-generated email notifications when a potentially infected file is identified.|
|suppress\_antivirus\_ui\_notification|true/false|any table|If true, stops Platform-generated UI notifications when a potentially-infected file is identified.|

**Related topics**  


[Altering tables and fields using dictionary attributes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/c_DictionaryAttributes.md)

