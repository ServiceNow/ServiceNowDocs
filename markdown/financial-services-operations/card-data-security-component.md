---
title: Card Data Security container
description: The Card Data Security container enables secure handling of Payment Card Information \(PCI\) card data within Financial Services Operations card dispute workflows through integration with a tokenizer service. This allows users to work with sensitive card information without exposing PCI data directly.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/card-data-security-component.html
release: brazil
topic_type: concept
last_updated: "2026-09-21"
reading_time_minutes: 4
keywords: [card data security container, pci card data, tokenizer service integration, card number reveal, reveal pan, mask pan, primary account number, pan, dispute workspace, ui builder component, payment card information, fso card number reveal viewport pages, zip file viewer, revealmode]
breadcrumb: [Card Data Security configuration, Dispute Management, Configure, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Card Data Security container

The Card Data Security container enables secure handling of Payment Card Information \(PCI\) card data within Financial Services Operations card dispute workflows through integration with a tokenizer service. This allows users to work with sensitive card information without exposing PCI data directly.

**Note:** Make sure you have set up your connections to the tokenizer service before using the container. See [Set up OAuth for Card Data Security](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-oauth-for-card-data-security.md) for more information.

## Key capabilities

The container supports the following container types. Each type uses an embedded iframe to isolate PCI data, and the data remains in the tokenizer service vault rather than in the ServiceNow instance.

-   **Display card data**: Secure card number display within the ServiceNow interface via integration with the tokenizer service. You can configure how much of the card number displays: the full number, a partially masked number with the last four digits visible, or a fully masked number. Preconfigured in Card Data Security as the card number reveal component, which displays a partially masked number by default.
-   **Display sensitive files**: Secure viewing and download of documents stored in the tokenizer service containing PCI data \(preconfigured in Card Data Security\), including individual files within a ZIP archive. These files display in the **Merchant** tab of the Attachments view.
-   **Input card data**: Secure card data input through embedded fields, such as card number, cardholder name, expiration date, CVV, PIN, and generic input fields. Not preconfigured in Card Data Security.
-   **Upload sensitive files**: Document upload functionality for files containing PCI data. Not preconfigured in Card Data Security.

## Implementing and modifying the component

This component displays within UI Builder views.

Two capabilities are preconfigured in Card Data Security: a card number reveal component and a secure attachment viewer. Use UI Builder to make changes to the preconfigured Card Data Security components.

You may also use UI Builder to implement features in the Card Data Security container that aren't preconfigured in Card Data Security, such as card number input and document upload.

For more information about this component's configuration options and adding it to a workspace, see the following resources:

-   [Component developer documentation for Card Data Security](https://developer.servicenow.com/dev.do#!/reference/next-experience/now-components/sn-card-data-security-container/overview)
-   [UI Builder setup documentation for Card Data Security](https://developer.servicenow.com/dev.do#!/reference/next-experience/now-components/sn-card-data-security-container/uib-setup)
-   [Customize UI Builder pages using components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/work-components.md)

## Card Number Reveal Component

After installing Card Data Security, the card dispute workflow includes this component as a preconfigured card number reveal component. This component is in the transaction record and the Card details section of the Dispute Workspace.

In the transaction record page, the value is derived from the PAN field of the payment card linked to the transaction.

In the dispute workspace, the value is the payment card's tokenized PAN from the disputed financial transaction.

**Note:** The tokenized PAN value from the tokenizer service is stored in the payment card record's PAN field. By default, the component displays a partially masked card number with the last four digits visible. Agents can reveal the full PAN, which the component detokenizes for display. For more information, see [Reveal a PAN in the workspace using Card Data Security](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/reveal-a-pan-using-card-data-security.md).

This component is a UI Builder page collection called **FSO Card Number Reveal Viewport Pages**.

Use UI Builder to move this component elsewhere as required.

1.  Add a viewport to your desired page.
2.  Add the **FSO Card Number Reveal Viewport Pages** page collection to the viewport.
3.  Create a Viewport load request and define the following values:

<table id="table_g4p_fvv_33c"><thead><tr><th>

Field

</th><th>

Value

</th></tr></thead><tbody><tr><td>

Viewport

</td><td>

Card Number Reveal Viewport

</td></tr><tr><td>

Viewport Route

</td><td>

&lt;The viewport variant you want to use - select the design from the dispute workspace or the record page form&gt;

</td></tr><tr><td>

Viewport Fields

</td><td>

&lt;The paymentCardSysId value.&gt;**Note:** This value is required for the component to function.

</td></tr></tbody>
</table>
Refer to the related links for more information.

## Displaying and downloading secure attachments

After installing Card Data Security, the Attachments view in the contextual side panel shows files stored in the tokenizer service vault in a separate **Merchant** tab at the transaction level. For more information, see [Manage attachments in Card Data Security](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/manage-attachments-in-card-data-security.md).

Files in the **Merchant** tab that are ZIP archives can be opened in a viewer to select, preview, and download individual files within the archive. For more information, see [Manage attachments in Card Data Security](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/manage-attachments-in-card-data-security.md).

**Related topics**  


[UI Builder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder-overview.md)

[Page collections](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/page-collections.md)

[Extend your UI experience with viewport components](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/viewports-overview.md)

