---
title: Create API key credentials for Terraform and VCS accounts account
description: Create API key credential for Terraform account and supported Version Control System \(VCS\) accounts that contain the Terraform template repositories.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/cloud-configuration-governance/create-vcs-credentials-for-terraform-connector.html
release: brazil
product: Cloud Configuration Governance
classification: cloud-configuration-governance
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Create a Terraform Enterprise or Terraform Cloud config provider, Configure, Cloud Services Catalog Terraform Connector, Support for continuous delivery \(configuration management\), Cloud Admin Portal, Cloud Provisioning and Governance administration guide, Cloud Provisioning and Governance, ITOM Cloud Accelerate, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create API key credentials for Terraform and VCS accounts account

Create API key credential for Terraform account and supported Version Control System \(VCS\) accounts that contain the Terraform template repositories.

## Before you begin

Role required: admin

## About this task

An API key credential is a secured record in the ServiceNow AI Platform that stores an API key such as Terraform Enterprise, Terraform Cloud, or VCS account API key. Cloud Services Catalog Terraform Connector uses the API key credential to connect with the account and discover its resources.

## Procedure

1.  Navigate to **All** &gt; **Cloud Provisioning and Governance** &gt; **Cloud Admin Portal**.

    The Cloud Admin Portal opens in a new browser tab.

2.  On the Cloud Admin Portal, navigate to **Manage** &gt; **Credentials**.

3.  Select **New**.

4.  Select **API Key Credentials**.

5.  On the form, fill in the fields.

    For description of the form fields, see [Cloud Services Catalog Terraform Connector API Key Credentials form reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/cloud-configuration-governance/cpg-terraform-connector-api-key-credentials-form-reference.md).

6.  Select **Submit**.


