---
title: SAP USMM-based optimization
description: SAP User License Measurement \(USMM\) rules map roles to the named user type for an SAP client, so you can optimize named user licensing.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/software-asset-management/usmm-optimization.html
release: brazil
product: Software Asset Management
classification: software-asset-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 4
keywords: [USMM, SAP USMM-based optimization, SAP User License Measurement, USMM rules, SAP named user type, USMM role optimization, SAP license optimization]
breadcrumb: [Software Asset Management publisher pack for SAP, Supported software publisher licenses, Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# SAP USMM-based optimization

SAP User License Measurement \(USMM\) rules map roles to the named user type for an SAP client, so you can optimize named user licensing.

The rules in the SAP USMM map roles to a named user type on a system client basis. If you want to apply these rules for named user licensing, ServiceNow AI Platform pulls the USMM rules and stores all information in the SAP USMM Rules \[samp\_sap\_usmm\_rule\] table. A scheduled job, **SAM - SAP USMM Based Optimization**, runs weekly to maximize licensing according to the USMM rules of a system client for the discovered user. This optimized named user type is populated in the USMM Named user type column in the SAP System Users \[samp\_sap\_system\_user\] table. For more information, see [Tables installed with the SAP publisher pack](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/component-installed-sap-plugin.md).

If you opt in to the USMM rules by selecting the **Use USMM Role Optimization** check box in the SAP Connection record, the Software Asset Management application uses the optimized USMM named user type during reconciliation. For more information about creating a connection profile to establish a connection between your SAP system and your ServiceNow instance, see [Establish an SAP connection using basic authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/add-sap-connection.md).

**Parent Topic:**[Software Asset Management publisher pack for SAP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/sap-publisher-pack.md)

**Related topics**  


[SAP publisher pack integration architecture]()

[Tables installed with the SAP publisher pack]()

[Transform maps for the SAP publisher pack]()

[SAP integration setup]()

[Establish an SAP connection using basic authentication]()

[Establish an SAP connection using OAuth 2.0]()

[Create software models for SAP]()

[Create entitlements for SAP]()

[Create a custom SAP named user type]()

[Map a role to a named user type]()

[Create custom SAP price lists]()

[Import custom SAP named user types]()

[Import custom SAP price lists]()

[User transaction activity for named user types]()

[Self-declaring SAP engine license usage]()

[Publisher overview for SAP in the Software Asset Workspace]()

