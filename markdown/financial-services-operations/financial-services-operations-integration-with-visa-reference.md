---
title: Components installed with Financial Services Operations Integration with Visa
description: Reference topics provide additional information on the installed components and subflows that you use to configure and administer Financial Services Operations Integration with Visa application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/financial-services-operations-integration-with-visa-reference.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Visa disputes reference, Dispute Management, Reference, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Components installed with Financial Services Operations Integration with Visa

Reference topics provide additional information on the installed components and subflows that you use to configure and administer Financial Services Operations Integration with Visa application.

**Important:** Set the `sn_bom_credit_card.is_visa_integration_enabled` property to `True` to enable Financial Services Operations Integration with Visa. By default, this property is set to `False`, so it needs to be updated manually. Financial Services Operations Integration with Visa will not function until this property is enabled. See [Properties installed with Financial Services Operations Integration with Visa](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/properties-installed-with-fso-integration-with-visa.md) for more information.

## Plugins installed

These plugins are installed with the Financial Services Operations Integration with Visa application \(com.sn\_fso\_intg\_visa\):

|Plugin|Description|
|------|-----------|
|Visa Spoke \[com.sn\_visa\_spoke\]|This application provides a list of actions to help users search for transactions, collaborate with merchants, manage disputes and perform other functions with enhanced security.|
|Dispute Rules Content Pack for Visa \[com.sn\_bom\_visa\_cp\]|This applications provides questionnaire for intake of dispute related information under various dispute categories as per Visa guidelines.|

-   **[Financial Services Operations Integration with Visa subflows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/components-installed-with-the-financial-services-operations-integration-with-visa.md)**  
You can use the following Financial Services Operations Integration with Visa application subflows to handle the card dispute management process.

**Parent Topic:**[Visa disputes reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/visa-disputes-reference.md)

