---
title: Business rules for TLM in EA Workspace
description: Business rules for Technology Lifecycle Management support technology lifecycle management in EA Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-portfolio-management/eaw-tpm-business-rules.html
release: brazil
topic_type: reference
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Configure Technology Lifecycle Management, Configure EA Workspace using the Setup page, Configure, Enterprise Architecture Workspace, Enterprise Architecture]
solution_area: IT
solution_area_id: SOLU055
---

# Business rules for TLM in EA Workspace

Business rules for Technology Lifecycle Management support technology lifecycle management in EA Workspace.

**Important:**

Technology Lifecycle Management \(TLM\) was previously known as Technology Portfolio Management \(TPM\). TPM and TLM refer to the same feature. Table names and scheduled job names continue to use TPM and haven't been renamed.

Whether your instance displays TPM or TLM also depends on your application versions. TLM labels appear only when both the Enterprise Architecture Workspace application \(version 9.2.1 or later\) and the Technology Lifecycle Management plugin, sn\_apm\_tpm \(version 1.11.0 or later\), are installed. If either application is on an earlier version, the interface continues to show TPM.

The following business rules are added for Technology Lifecycle Management \(TLM\) in EA Workspace.

|Business rule|Table|Description|
|-------------|-----|-----------|
|**TPM Audit on TPM Lifecycle Exception**|TPM technology lifecycle exception \[sn\_apm\_tpm\_technology\_lifecycle\_exception\]|Fetches the life cycles that were approximated or couldn't be found from Software Asset Management \(SAM\) Professional or Hardware Asset Management \(HAM\) Professional.|

**Parent Topic:**[Configure Technology Lifecycle Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-portfolio-management/eaw-config-tech-portfolio-mgmt.md)

**Related topics**  


[Activate the Technology Lifecycle Management \(TLM\) plugin](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-portfolio-management/eaw-install-tpm.md)

