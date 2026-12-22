---
title: Install the B2B integration components to Salesforce
description: Use the Salesforce CLI to deploy the components that connect ServiceNow CPQ to Salesforce B2B Commerce.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/cpq-b2b-install-components.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 2
breadcrumb: [ServiceNow CPQ integration with Salesforce B2B Commerce, ServiceNow CPQ with other apps, Integrate, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Install the B2B integration components to Salesforce

Use the Salesforce CLI to deploy the components that connect ServiceNow CPQ to Salesforce B2B Commerce.

## Before you begin

Commerce must be enabled in Salesforce.

The ServiceNow CPQ Base Managed Package must be installed.

Role required: system\_administrator or equivalent.

## About this task

The deployment installs the components in the cpq-b2b.zip file to your Salesforce org. The post-installation tasks in this set must be completed after the deployment.

## Procedure

1.  Install the CLI \(Salesforce Command Line Interface\), if it isn't already installed.

    For instructions, see [Install Salesforce CLI](https://developer.salesforce.com/docs/atlas.en-us.sfdx_setup.meta/sfdx_setup/sfdx_setup_install_cli.htm).

2.  Download the cpq-b2b.zip file from [github.com](https://github.com/logikioopensource/b2b-accelerator/tree/main).

    -   On Mac, double-click the file. Its contents are extracted automatically to the same location.
    -   On Windows, right-click the file, and then select **Extract All**. Follow the prompts on screen.
3.  Start Terminal \(Mac or Linux\) or PowerShell \(Windows\).

4.  Navigate to the directory that contains the extracted files.

    For example, if you extracted the files to the Downloads folder, enter `cd Downloads/logik.io-b2b`.

5.  Run the `ls` command to list the files and folders in the directory.

    You should see `src`, `sfdx-project.json`, and a plain text copy of this guide.

    \[Omitted image "cpq-integration-SFB2B-ls.png"\] Alt text: JSON file details

6.  Run the following command.

    ```
    sfdx auth:web:login --setalias myOrg -r https://example-dev-ed.my.salesforce.com
    ```

    -   Replace the URL that follows `-r` with the URL of the Salesforce org where the ServiceNow CPQ B2B integration will be set up.
    -   The text that follows `--setalias` is a nickname that identifies the Salesforce org. This guide uses `myOrg`. Use your own alias in the following steps.
    The URL is opened in your default browser.

7.  Log in to Salesforce.

8.  Authorize the **Salesforce CLI** connected app.

9.  Run the following command to deploy the components:

    ```
    sfdx force:source:deploy -p src -u myOrg
    ```

    After a few moments, the command line returns the confirmation message `Deploy Succeeded.`

    \[Omitted image "cpq-integration-SFB2B-deploy-succeeded.png"\] Alt text: JSON file details

    If the Salesforce org isn't open in a browser, run the following command to open it:

    ```
    sfdx force:org:open -u myOrg
    ```


## Result

The B2B integration components are deployed to your Salesforce org.

## What to do next

Complete the post-installation tasks in Salesforce. Start with setting field-level security for the B2B fields.

**Parent Topic:**[ServiceNow CPQ integration with Salesforce B2B Commerce](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/logik_io_integration_with_salesforce_b2b_commerce.md)

**Related topics**  


[Set field-level security for B2B integration fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-b2b-field-level-security.md)

[Add to Cart API](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-b2b-add-to-cart-api.md)

[Obtain and apply the runtime token](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-b2b-runtime-token.md)

[Set Visualforce page access for the configurator](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-b2b-visualforce-page-access.md)

