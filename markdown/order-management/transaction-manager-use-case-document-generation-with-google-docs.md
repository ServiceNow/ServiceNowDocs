---
title: Generate documents with Google Docs
description: Generate documents from ServiceNow Quote Experience by using Google Docs and Google Apps Script.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/transaction-manager-use-case-document-generation-with-google-docs.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 6
breadcrumb: [ServiceNow Quote Experience: Use cases, ServiceNow CPQ, Configure, price, quote, Reference, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Generate documents with Google Docs

Generate documents from ServiceNow Quote Experience by using Google Docs and Google Apps Script.

## Before you begin

Role required: None

## About this task

To generate a document from ServiceNow Quote Experience, Google Docs combined with Google Apps Script provides an efficient solution. By creating custom APIs using Apps Script, you can receive GET and POST requests from a direct URL. This eliminates the need for middleware, streamlining integration with ServiceNow CPQ or ServiceNow Quote Experience.

You can trigger document generation by either of the following methods:

-   ServiceNow CPQ Webhook: Automatically sends POST requests to initiate document creation.
-   ServiceNow Quote Experience: Use this for managing and automating processes.

## Procedure

1.  Set up a Google Doc to pull ServiceNow CPQ data.

    1.  Open the Google Doc where you want to integrate the script.

    2.  In the menu bar, navigate to **Extensions** &gt; **Apps Script** to open the development environment.

        \[Omitted image "cpq-txn-mgr-use-case-doc-gen-script-loc.jpeg"\] Alt text: BOM \[Omitted image "cpq-txn-mgr-use-case-doc-gen-script-interface.png"\] Alt text: Script

    3.  Use the Apps Script editor to write custom JavaScript to process data and interact with Google Docs.

2.  Write the Apps Script code.

    Google Apps Script uses GET and POST request handlers:

    -   GET requests \(`doGet`\) respond with a simple text output, useful for verifying that the web app is running.
    -   POST requests \(`doPost`\) handle incoming data \(usually JSON\), generate the document based on the template, and return a link to the newly created document.
    This [video](https://www.youtube.com/watch?v=N3vnUgjQCGU) explains how `doGet` and `doPost` work in a Google Doc Apps Script.

    When using ServiceNow Quote Experience, transform the JSON before sending it to Google Docs. If you are using a webhook, see [Webhooks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-webhooks.md) for how the data is sent to Google Docs.

    1.  Define the Transform Template and send it as a POST to the `doPost` function.

        The following code block shows an example Transform Template:

        ```
        { 
          "transaction": { 
            "uuid": "{{txn.uuid}}", 
            "term": {{txn.term}}, 
            "stage": "{{txn.stage}}", 
            "status": "{{txn.status}}", 
            "account": "{{txn.account}}", 
            "endDate": "{{txn.endDate}}", 
            "netTotal": {{txn.netTotal}}, 
            "termUnit": "{{txn.termUnit}}", 
            "createdBy": "{{txn.createdBy}}", 
            "quoteName": "{{txn.quoteName}}", 
            "startDate": "{{txn.startDate}}", 
            "accountName": "{{txn.accountName}}", 
            "createdDate": "{{txn.createdDate}}", 
            "opportunity": "{{txn.opportunity}}", 
            "paymentTerm": "{{txn.paymentTerm}}", 
            "quoteNumber": "{{txn.quoteNumber}}", 
            "contractTerm": {{txn.contractTerm}}, 
            "contractType": "{{txn.contractType}}", 
            "currencyCode": "{{txn.currencyCode}}", 
            "estTaxAmount": {{txn.estTaxAmount}}, 
            "modifiedDate": "{{txn.modifiedDate}}", 
            "billToAddress": "{{txn.billToAddress}}", 
            "hardwareTotal": {{txn.hardwareTotal}}, 
            "servicesTotal": {{txn.servicesTotal}}, 
            "shipToAddress": "{{txn.shipToAddress}}", 
            "softwareTotal": {{txn.softwareTotal}}, 
            "discountAmount": {{txn.discountAmount}}, 
            "expirationDate": "{{txn.expirationDate}}", 
            "lastModifiedBy": "{{txn.lastModifiedBy}}", 
            "primaryContact": "{{txn.primaryContact}}", 
            "customerSegment": "{{txn.customerSegment}}", 
            "discountPercent": {{txn.discountPercent}}, 
            "transactionType": "{{txn.transactionType}}", 
            "estTaxPercentage": {{txn.estTaxPercentage}}, 
            "agreementDiscount": {{txn.agreementDiscount}}, 
            "taxEntityLocation": "{{txn.taxEntityLocation}}", 
            "transactionNumber": {{txn.transactionNumber}}, 
            "totalPriceEstimate": {{txn.totalPriceEstimate}}, 
            "overallDealDiscount": {{txn.overallDealDiscount}}, 
            "annualTransactionBands": "{{txn.annualTransactionBands}}", 
            "annualTransactionCount": {{txn.annualTransactionCount}}, 
            "accountSpecificDiscount": {{txn.accountSpecificDiscount}} 
          },   
          "lines": [
          {{#each lines}} 
            { 
              "uuid": "{{txn.line.uuid}}", 
              "productInfo": {
                "productId": "{{txn.line.productId}}",
                "productSku": "{{txn.line.productSku}}",
                "productCode": "{{txn.line.productCode}}",
                "productName": "{{txn.line.productName}}",
                "productType": "{{txn.line.productType}}",
                "productDescription": "{{txn.line.productDescription}}"
              },
              "pricing": {
                "netPrice": {{txn.line.netPrice}},
                "listPrice": {{txn.line.listPrice}},
                "discountAmount": {{txn.line.discountAmount}},
                "discountPercent": {{txn.line.discountPercent}},
                "netTotal": {{txn.line.netTotal}},
                "customerLineDiscount": {{txn.line.customerLineDiscount}},
                "agreementLineDiscount": {{txn.line.agreementLineDiscount}}
              },
              "dates": {
                "startDate": "{{txn.line.startDate}}",
                "endDate": "{{txn.line.endDate}}",
                "createdDate": "{{txn.line.createdDate}}",
                "modifiedDate": "{{txn.line.modifiedDate}}"
              },
              "quantity": {{txn.line.quantity}},
              "currencyCode": "{{txn.line.currencyCode}}",
              "configUUID": "{{txn.line.configUUID}}",
              "orderDetails": {
                "globalOrder": {{txn.line.globalOrder}},
                "orderNumber": {{txn.line.orderNumber}},
                "transactionLineNumber": {{txn.line.transactionLineNumber}}
              },
              "termDetails": {
                "term": {{txn.line.term}},
                "termUnit": "{{txn.line.termUnit}}",
                "termMultiplier": {{txn.line.termMultiplier}}
              },
              "approvals": "{{txn.line.approvals3}}",
              "lastModifiedBy": "{{txn.line.lastModifiedBy}}"
            }
            {{#unless @last}},{{/unless}} 
          {{/each}}
          ]
        }
        ```

    2.  Set up the `doGet` function.

        If you do not set the `doGet` function and try to access the URL, you receive an error. If you are not using `doGet` for other purposes, set it to the following and modify the text as needed:

        ```
        function doGet(e) {
          return ContentService.createTextOutput('Document Generation Web App is running.');
        }
        ```

        When you access the live URL, you receive a confirmation message:

        \[Omitted image "cpq-txn-mgr-use-case-doc-gen-msg.png"\] Alt text: Message:Document Generation Web App is running.

    3.  Define the `doPost` function to handle incoming POST requests and call your custom document generation function.

        The `doPost` function handles Webhook or integration payloads sent from ServiceNow CPQ via POST requests. In your Google Apps Script, the `doPost` function receives a POST request containing JSON data to populate into a Google Doc template. The main logic for replacing placeholders \(such as `{{EXAMPLE}}`\) with actual values is placed in a separate function called from `doPost`.

        The following code block shows an example structure:

        ```
        function doPost(e) {
          // Parse the JSON data from the POST request
          const postData = JSON.parse(e.postData.contents);
        
          // Call the function to create and populate the Google Doc
          const docLink = createGoogleDocFromTemplate(postData);
        
          // Return the public link to the generated document in the response
          return ContentService.createTextOutput(docLink);
        }
        ```

        In this code:

        -   The `postData` object contains the parsed data sent in the POST request.
        -   `createGoogleDocFromTemplate(postData)` is the function you define to handle Google Docs generation.
        -   The `docLink` is the public link to the generated Google Doc, returned to the caller.
    4.  Create the `createGoogleDocFromTemplate` document generation function.

        This function:

        1.  Makes a copy of a Google Doc template.
        2.  Replaces placeholders \(for example, `{{EXAMPLE}}`\) in the document with the corresponding data.
        3.  Returns a public link to the generated document.
        The following code block shows an example `createGoogleDocFromTemplate` function:

        ```
        function createGoogleDocFromTemplate(data) {
          // Specify the ID of the Google Doc template
          var templateId = 'YOUR_TEMPLATE_DOC_ID_HERE';
          // Make a copy of the template
          var templateDoc = DriveApp.getFileById(templateId).makeCopy();
          var doc = DocumentApp.openById(templateDoc.getId());
          var body = doc.getBody();
          // Replace placeholders with actual data from the POST request
          body.replaceText('{{ACCOUNT_NAME}}', data.transaction.accountName);
          body.replaceText('{{QUOTE_NUMBER}}', data.transaction.quoteNumber);
          body.replaceText('{{USER}}', data.transaction.createdBy);
          // Continue to replace all other placeholders...
          // Save and close the document
          doc.saveAndClose();
          // Make the document public (optional, based on your needs)
          templateDoc.setSharing(DriveApp.Access.ANYONE, DriveApp.Permission.VIEW);
          // Return the public link to the newly created document
          return templateDoc.getUrl();
        }
        ```

        In this function:

        -   The `templateId` variable stores the Google Doc template's ID. Replace `'YOUR_TEMPLATE_DOC_ID_HERE'` with the actual ID of your template.
        -   `makeCopy()` creates a copy of the template.
        -   `replaceText('{{EXAMPLE}}', data.key)` replaces each placeholder in the document with actual data from the incoming POST request. For example, `{{ACCOUNT_NAME}}` is replaced by `data.transaction.accountName`.
        -   The document is made public with `setSharing()`. Adjust the sharing settings as needed.
3.  Set up logging to monitor and debug your script.

    1.  Navigate to **View** &gt; **Executions** to check outputs from your script.

        Google Apps Script includes built-in logging via `Logger.log()` for debugging. For more detailed logging, connect your project to Google Cloud Platform.

    2.  Connect your project to Google Cloud Platform to view logs in the Google Cloud Logs Explorer.

    3.  In the Google Cloud Logs Explorer, apply the filter `resource.type="app_script_function"` to view logs related to your app.

4.  Deploy the Apps Script as a web app.

    1.  In the Apps Script editor, select **Deploy** in the top right corner, then select **Deploy as web app**.

    2.  Set the project version and define who can access the app.

        -   **Execute as**: Set to **Me** so the script runs with your permissions.
        -   **Who has access**: Select **Anyone** for public access.
        \[Omitted image "cpq-txn-mgr-google-apps-script-editor-new-deployment.png"\] Alt text: New deployment user interface

    3.  Select **Deploy** to complete the deployment.

        After deployment, you receive two URLs. The ellipsis \(...\) represents the unique Apps Script number for your script:

        -   Live: `https://script.google.com/macros/s/.../exec`
        -   Dev: `https://script.google.com/macros/s/.../dev`
        Use the Dev URL to test your script with real data before pushing changes live.

5.  Redeploy the script when changes are made.

    Each redeployment requires a new version of your script.

    1.  In the Apps Script editor, select **Deploy** in the top right corner.

    2.  Select **Manage deployments**.

    3.  In the Deployments window, select **Edit** on the existing deployment, or create a new deployment.

    4.  Select **Select Version**, then select **New version**.

        In the pop-up window, you can give your version a name or description. This is optional but helpful for tracking changes.

    5.  Select **Save** to create the new version.

6.  Manage or roll back deployments as needed.

    1.  In the Apps Script editor, select **Deploy**, then select **Manage deployments**.

        All active versions of your script are displayed. You can edit, delete, or redeploy any version by selecting the three-dot menu next to the version:

        -   Edit: Update an existing deployment to point to a new version.
        -   Delete: Remove the deployment. The live link stops working if the deployment is deleted.
    2.  To roll back to an older version, find the previous version and select **Edit**.

    3.  Select the earlier version from the **Select Version** menu, then select **Deploy** to activate it.


**Parent Topic:**[ServiceNow Quote Experience: Use cases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/transaction-manager-use-cases.md)

