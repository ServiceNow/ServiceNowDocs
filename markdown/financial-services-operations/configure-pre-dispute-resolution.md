---
title: Pre-dispute resolution configuration
description: Pre-dispute resolution services require different setup steps depending on the provider. Verifi CDRN requires a connection and a few setup tasks. Ethoca Alerts needs no configuration unless you automate it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/configure-pre-dispute-resolution.html
release: brazil
topic_type: concept
last_updated: "2026-11-13"
reading_time_minutes: 1
keywords: [configure, pre-dispute resolution, Verifi CDRN, Ethoca Alerts]
breadcrumb: [Dispute Management, Configure, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Pre-dispute resolution configuration

Pre-dispute resolution services require different setup steps depending on the provider. Verifi CDRN requires a connection and a few setup tasks. Ethoca Alerts needs no configuration unless you automate it.

## Configuration overview for Verifi CDRN

Before you begin, confirm that Financial Services Card Operations is installed and that your organization is onboarded with Verifi. If you haven't chosen a service yet, see [Pre-dispute resolution services and workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/explore-pre-dispute-resolution.md).

Complete these tasks in order:

1.  Install Financial Services Operations Integration with Verifi.

    The Verifi Spoke is installed as a dependency.

2.  [Configure Financial Services Operations Integration with Verifi](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/configure-financial-services-integration-with-verifi-cdrn.md)

    Connect to the Verifi CDRN API, schedule case status checks, and turn on the integration. The integration is turned off by default. Until you turn it on, agents record merchant collaboration manually.


## Configuration overview for Ethoca Alerts

-   To use Ethoca Alerts in the standard dispute workflow, no configuration is needed. Agents work with Ethoca directly and record the merchant collaboration outcome on the dispute task.
-   To automate the exchange, [set up the Ethoca spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/set-up-ethoca-spoke.md). Before you begin, get the certificate, key alias, consumer key, and keystore password for your Ethoca account. You need the credential\_admin role to create and manage the Ethoca credential. Create credentials for both the Ethoca and Ethoca Alerts connection and credential aliases, and set their **Access mode** to **Instance**. Then build flows that call the spoke actions, including Ethoca Consumer Clarity lookups.

