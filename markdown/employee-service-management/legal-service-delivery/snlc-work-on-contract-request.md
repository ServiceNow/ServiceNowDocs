---
title: Work on NDA legal requests
description: As a member of the legal contracts support team, work on the legal request. Upload the revised document to the request and send the document to the requester from within the request.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/legal-service-delivery/snlc-work-on-contract-request.html
release: australia
product: Legal Service Delivery
classification: legal-service-delivery
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 9
breadcrumb: [Non-disclosure agreement requests, Use, Contract Management Pro for Legal Service Delivery, Integration with ServiceNow applications, Legal Service Delivery, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Work on NDA legal requests

As a member of the legal contracts support team, work on the legal request. Upload the revised document to the request and send the document to the requester from within the request.

## Before you begin

The practice area lead or group manager should have assigned you the request. If not, you can open the request to [assign it to yourself or someone in the group]().

Role required: sn\_lg\_cnt.contract\_fulfiller

## About this task

As a collaborator added to a request, you can access and work on the request just as assignees can. However, you can't modify the **Assigned to** and **Assignment group** fields.

## Procedure

1.  Assign a legal request to yourself or to someone in your assignment group.

    For more information, see [Assign a legal request]()

2.  Start working on a legal request.

    1.  Navigate to **All** &gt; **Legal Request** &gt; **Legal Counsel Center**.

    2.  Select the list icon \(\[Omitted image "lsd-lcc-list-icon.png"\] Alt text: List icon\).

    3.  Select **Legal requests**.

    4.  Select **Assign to me**.

    5.  Open the legal request from the list.

    6.  Select **Start work**.

    The state of the legal request updates to Work in progress.

3.  In the **Lists** tab, navigate to **Legal Requests** or **Contract Requests**.

<table id="choicetable_jhj_kb3_gtb"><thead><tr><th align="left" id="d579099e180">

Option

</th><th align="left" id="d579099e183">

Steps

</th></tr></thead><tbody><tr><td id="d579099e189">

**As an assignee**

</td><td>

1.  Select the **Assigned to Me** option.
2.  Select a contract request to work on.


</td></tr><tr><td id="d579099e210">

**As a collaborator**

</td><td>

1.  Select the **Collaborations** option.
2.  Select a contract request to work on.


</td></tr></tbody>
</table>4.  If you need help from other fulfillers to work on the legal request, add them in the **Collaborators** field.

    **Note:** Users with the sn\_lg\_contracts.contracts\_fulfiller role are listed in the **Collaborators** field.

    The collaborators are notified via email that they have been added as collaborators to a legal request.

5.  In the legal request, update the **Watch list**, **Collaborators**, and **Requested for**.

    Any changes done to the **Watch list**, **Collaborators**, and **Requested for** are synced to the contract request.

6.  Update a company name by selecting its name in the **Company** field.

    If the company name is not listed in the **Company** field, select the **Add new company name** check box and then enter the company name in the **New company legal name** field.

7.  If you have opened a contract request from the **Legal requests** listing, select the **Contract Requests** tab.

8.  Initiate an ad hoc approval for the contract document revision when an approval is required from other stakeholders.

    For more information, see [Initiate an ad hoc approval for a contract document revision](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-service-delivery/snlc-initiate-approval-cr.md).

9.  Add internal or external signatories to the contract request by accessing the **Signatories** tab and selecting **Add**.

    **Note:** You can add signatories in NDA legal requests only when the contract is generated from a template configured with signature blocks.

<table id="choicetable_v3x_kwb_5bc"><thead><tr><th align="left" id="d579099e352">

Option

</th><th align="left" id="d579099e355">

Steps

</th></tr></thead><tbody><tr><td id="d579099e361">

**Internal**

</td><td>

1.  In the **Internal Signer** field, enter the name of the signer.

The fields **Authorized signatory name**, **Signatory**, and **Signatory email** are automatically populated.

2.  In the **Signatory order** field, enter the order in which the contract should be sent to signers for an e-signature. The system starts sending the contract to the external signer with the lowest number.

**Note:** You can assign the same signing order to multiple signatories when you want them to sign the contract simultaneously. Signatories with the same signing order receive signature requests at the same time.

3.  In the **Signatory Role** field, select the role for the signatory.

**Note:** The field is enabled only for Docusign electronic signature. For wet signature and offline signature, the field is inactive and the default value is set to **Signer**.

The **Signatory Role** field is visible only when the **sn\_cm\_core.enable\_docusign\_signature\_roles** system property is set to `true`.

To enable this property, see [Enable signatory roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-enable-signatory-roles.md). For more information about signatory roles, see [Signatory roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-signatory-roles.md).

4.  Select **Add**.


</td></tr><tr><td id="d579099e451">

**External**

</td><td>

1.  In the **Authorized signatory name** field, enter the external signer's name.
2.  In the **Signatory** field, enter the external signer's title.
3.  In the **Signatory email** field, enter the external signer's email address.
4.  In the **Signatory order** field, enter the order in which the contract should be sent to signers for an e-signature. The system starts sending the contract to the external signer with the lowest number.

**Note:** You can assign the same signing order to multiple signatories when you want them to sign the contract simultaneously. Signatories with the same signing order receive signature requests at the same time.

5.  In the **Signatory Role** field, select the role for the signatory.

**Note:** The field is enabled only for Docusign electronic signature. For wet signature and offline signature, the field is inactive and the default value is set to **Signer**.

The **Signatory Role** field is visible only when the **sn\_cm\_core.enable\_docusign\_signature\_roles** system property is set to `true`.

To enable this property, see [Enable signatory roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-enable-signatory-roles.md). For more information about signatory roles, see [Signatory roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-signatory-roles.md).

6.  Select **Add**.


</td></tr></tbody>
</table>10. Remove the signatories from the contract request by accessing the **Signatories** tab, selecting the signatory, and selecting **Remove**.

    **Note:** You can remove signatories in NDA legal requests only when the contract is generated from a template configured with signature blocks.

11. In the **Signatories** tab, select **Sync signatories** to update the contract document with the latest signatory details.

    For more information, see [Updating and synchronizing signatories](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-service-delivery/snlc-update-sync-signatories.md)

    **Note:** This option is not available on Contract Management Pro starting with version 1.2.1.

12. In the Activity section, review the changes requested by the requester and make the necessary changes in the contract document.

13. Upload the revised contract document.

    1.  In the **Contract documents** tab, select **Create Revision**.

    2.  In the Create revision dialog box, select the source of the updated contract and upload a new document revision.

        -   **Computer**

            Select this option to upload a file from your system. The **Attachment** field appears. Select **Attach File** and upload the updated contract from your system.

        -   **Activity stream**

            Select this option to select a document from the activity stream. The **Document** field appears. Select the document in the activity stream.

            The activity stream includes documents attached while requesting changes for a contract or documents received through email.

        -   **External storage**

            Select this option if external storage is enabled. The **Document** field appears. Select the updated contract from external storage.

    3.  Add work notes to provide any information on the attached document.

    4.  Select **Create**.

    The attached document is added to the request. The revision number of the latest document is one higher than the previous document revision number. The document is listed in the **Contract document** tab.

14. When a legal request changes, create a new version of the contract document with updated metadata and signatories and retain the changes in the previous version by selecting **Sync document**.

    For more information, see [Synchronize a non-disclosure agreement document after modifying a self-served contract request \(Contract Management Pro 1.2.1\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-service-delivery/snlc-sync-doc.md).

    **Note:** This option is available on Contract Management Pro starting with version 1.2.1.

15. For any changes in legal request, select **Regenerate**.

    This creates a new version of the contract document with updated metadata and signatories, and discard the changes in the previous version. For more information, see [Regenerate contract document after modifying request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-service-delivery/snlcregen-contract-doc.md).

16. Set up an email to stakeholders to request to have the completed contract document reviewed and the changes confirmed.

    1.  Select **Compose Email**.

    2.  In the **New Email Draft** tab, add recipients' email addresses in the **To**, **CC**, and **BCC** fields as appropriate.

        The **CC** field is automatically populated with the requester's email address.

    3.  Enter the subject of the email in the **Subject** field.

        The short description of the request is populated by default.

    4.  In the **Attachments** field, select **+Add File**.

    5.  Select whether the file source is your computer or an attachment to a record and select the file to be attached.

        If you've marked a contract document revision as Ready, it's attached to the email by default.

    6.  Either enter your own message in the email body or copy and paste the content from an email response template into the email body.

        Using response templates, you can insert predefined content into the email body. Select the response template icon \(\[Omitted image "response-template-email-icon.png"\] Alt text: Response template icon.\) and find an appropriate response template based on the subject of your email. Copy and paste the template's content into the email body.

        **Note:** Only response templates configured for the email channel are available to use. For more information, see [Response templates configured for email channel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-request-management/create-lsd-response-template.md).

    7.  Either send the email immediately or indicate that it should be sent later.

        -   To send the email immediately, select **Send email**.
        -   To indicate that the email should be sent later, select **Save as draft**.

            If you choose to save the email as a draft, you can modify it later. If a newer document revision has been posted, you have to substitute that revision for the document you attached.


-   **[Synchronize a non-disclosure agreement document after modifying a self-served contract request \(Contract Management Pro 1.2.1\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-service-delivery/snlc-sync-doc.md)**  
Synchronize the contract document for non-disclosure agreements contract requests to create a new revision of the document with updated metadata and signatories while retaining the changes made in the previous version of the contact document.
-   **[Regenerate contract document after modifying request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-service-delivery/snlcregen-contract-doc.md)**  
As a legal user or legal fulfiller, regenerate the contract document for non-disclosure agreement contract requests when the legal request has been modified.
-   **[Updating and synchronizing signatories](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-service-delivery/snlc-update-sync-signatories.md)**  
As a legal user or fulfiller, update and sync signatory details when the contract submission has failed, or contract document cannot be sent due to incomplete signatory information.
-   **[Reviewing and finalizing a self-served contract document](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-service-delivery/snlc-review-finalize-contract.md)**  
Review and finalize the contract document generated after the self-serve contract request is submitted, then send it for signature.
-   **[Initiate an ad hoc approval for a contract document revision](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-service-delivery/snlc-initiate-approval-cr.md)**  
Initiate an ad hoc approval for a contract document revision from a user or a user group.
-   **[Send a non-disclosure agreement document for signature](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/legal-service-delivery/snlc-send-doc-sign-nda.md)**  
Send a finalized non-disclosure agreement contract document to the specified signatories for signature.

**Parent Topic:**[Non-disclosure agreement requests]()

