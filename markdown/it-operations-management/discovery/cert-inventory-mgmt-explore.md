---
title: Exploring Certificate Inventory and Management
description: Certificate Inventory and Management serves as a centralized and automated solution for handling the complexities of certificate management. It enhances security, ensures compliance, and provides a streamlined approach to managing the life cycle of digital certificates within an organization.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery/cert-inventory-mgmt-explore.html
release: australia
product: Discovery
classification: discovery
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Certificate Inventory and Management, ITOM Visibility, IT Operations Management]
---

# Exploring Certificate Inventory and Management

Certificate Inventory and Management serves as a centralized and automated solution for handling the complexities of certificate management. It enhances security, ensures compliance, and provides a streamlined approach to managing the life cycle of digital certificates within an organization.

## Certificate Inventory and Management overview

Certificate Inventory and Management is a centralized and automated solution designed to streamline the tracking and management of digital certificates in an IT infrastructure. By automating the discovery, inventory, and monitoring processes, Certificate Inventory and Management enables organizations to maintain a comprehensive record of certificates, including essential details like expiration dates and issuers.

The system facilitates real-time tracking, automates routine tasks such as renewals, and supports customization to align with specific organizational needs. With integration capabilities into existing CI-based Discovery schedules and support for IPv6, Certificate Inventory and Management offers flexibility and efficiency in managing the entire life cycle of certificates. Role-based access control ensures secure and tailored usage, while alerts and notifications keep administrators informed about critical events, contributing to enhanced security, compliance, and operational efficiency in certificate management.

Domain separation is supported in Certificate Inventory and Management, certificate records and certificate tasks can be separated by domain. With domain separation, you can control the visibility of certificate data across domains.

## Certificate Inventory and Management workflow

Certificate Inventory and Management streamlines the process of scanning for certificates by automatically detecting them on specific ports through your established Configuration Item \(CI\)-based Discovery schedules. Additionally, Certificate Inventory and Management empowers users with the flexibility to generate new Discovery schedules tailored for scanning individual URLs. This dynamic approach ensures a robust and adaptable method for discovering and managing certificates, contributing to a secure and well-organized IT infrastructure.

\[Omitted image "cert\_mgmt\_flow\_v2.png"\] Alt text: Certificate Inventory and Management workflow.

For more information on how Certificate Inventory and Management works, see [Certificate Inventory and Management process flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/cert-inventory-mgmt-process.md).

## Certificate Inventory and Management benefits

<table id="table_cyj_b4p_31c"><thead><tr><th>

Benefit

</th><th>

Feature

</th><th>

Users

</th></tr></thead><tbody><tr><td>

Management of TLS certificates by maintaining a centralized inventory, prioritizing certificates, and leveraging renewal workflows to prevent costly outages and ensure a secure environment.

</td><td>

[Configuring Certificate Inventory and Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/cert-inventory-mgmt-config.md)

</td><td>

Discovery administrator \[discovery\_admin\]

Certificate administrator \[sn\_disco\_certmgmt.pki\_admin\]

</td></tr><tr><td>

Automated features to streamline tracking, preventing manual oversight of a large volume of certificates. Embrace a proactive approach by staying informed about impending expirations, contributing to a well-managed and secure certificate environment.

</td><td>

[Automated certificate management with ACME](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/exploring-acme.md)

</td><td>

Certificate user\[sn\_disco\_certmgmt.pki\_user\]

</td></tr><tr><td>

A secure and compliant certificate environment is maintained by overseeing, approving, validating, and authorizing necessary actions related to certificate tasks and flows. This comprehensive approach ensures that certificate renewal tasks and incidents for expired certificates are appropriately addressed, contributing to a robust security framework.

</td><td>

[Approve certificate tasks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery/approve-cert-task.md)

</td><td>

Certificate approver \[sn\_disco\_certmgmt.pki\_approver\]

</td></tr></tbody>
</table>