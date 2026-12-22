---
title: Install the Salesforce Transaction Manager Integration Package extension
description: To use Transaction Manager with Salesforce, you must first follow these steps to install and configure the Salesforce Transaction Manager Integration Package Extension.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/installing-the-salesforce-transaction-manager-integration-package-extension.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 11
breadcrumb: [ServiceNow CPQ with other apps, Integrate, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Install the Salesforce Transaction Manager Integration Package extension

To use Transaction Manager with Salesforce, you must first follow these steps to install and configure the Salesforce Transaction Manager Integration Package Extension.

## Before you begin

Your ServiceNow CPQ environment must be integrated with a Salesforce org, and Transaction Manager must be enabled. If your Salesforce org has no ServiceNow CPQ packages installed, install version 2.7 or later of the ServiceNow CPQ Managed Package. For instructions, see [Set up environments linked to Salesforce orgs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/installation-and-setup-guide-for-environments-linked-to-salesforce-org.md).

**Note:** ServiceNow CPQ Transaction Manager has no dependencies on Salesforce CPQ. You can ignore any steps or references specific to Salesforce CPQ.

Submit a support ticket requesting Transaction Manager be turned on in your ServiceNow CPQ environment.

Contact ServiceNow customer support for information on the latest version and how to access the managed package for installation.

Role required: None

## About this task

The ServiceNow CPQ Transaction Manager Extension is a package of components that Salesforce administrators install on their Salesforce environment to facilitate the integration between Salesforce and ServiceNow CPQ Transaction Manager.

You can install the package for admins only, for all users, or for specific profiles. The package includes permission sets for Transaction Manager that can be assigned to individuals or replicated on profiles. The permission sets appear as the **Logik.ai Full Access** option in **Permission Sets**, under **Users** in Salesforce Setup.

After it is installed, the version of the package appears in the **Installed Packages** section of Salesforce Setup.

\[Omitted image "cpq-txn-mgr-logik-txn-mgr-extension.png"\] Alt text: Salesforce Setup → Installed Packages

## Procedure

1.  Enable custom address fields in your Salesforce environment.

    The Salesforce environment must have Custom Address Fields enabled. For more information, see [Enable Custom Address Fields](https://help.salesforce.com/s/articleView?id=sf.fields_caf_enable.htm&type=5).

2.  Allow security exceptions for ServiceNow CPQ in Salesforce.

    1.  From Salesforce Setup Home, navigate to **Settings** &gt; **Security** &gt; **Trusted URLs** and create a new trusted URL.

    2.  Provide an API name.

    3.  Enter the URL of the ServiceNow CPQ environment.

        \[Omitted image "cpq-salesforce-logik-env-url.jpeg"\] Alt text: Enable Custom Address Fields

    4.  Under CSP Directives, verify that at least **frame-src \(iframe content\)** is enabled.

    5.  Select **Save**.

        \[Omitted image "cpq-salesforce-trusted-urls.jpeg"\] Alt text: Enable Custom Address Fields

    6.  To configure remote site settings, from Salesforce Setup Home, navigate to **Settings** &gt; **Security** &gt; **Remote Site Settings** and create a new remote site.

    7.  Provide a name.

    8.  Enter the URL of the ServiceNow CPQ environment.

        \[Omitted image "cpq-salesforce-remote-site-name.jpeg"\] Alt text: Remote settings

    9.  Select **Save**.

    10. To allow microphone access for Cosmo Converse \(currently in beta\), from Setup Home, navigate to **Settings** &gt; **Security** &gt; **Session Settings**.

        Cosmo Converse enables users to communicate with Transaction Manager by voice. By default, this feature is not enabled. To use Cosmo Converse, submit a support ticket that describes your use case. To prepare for Cosmo Converse, update Salesforce settings to allow microphone access.

    11. Under **Browser Feature Permissions**, verify that the **Include Permissions-Policy HTTP header** check box is cleared.

        \[Omitted image "cpq-salesforce-session-settings.jpeg"\] Alt text: Session settings

    12. If you changed the check box, select **Save**.

3.  Set up the ServiceNow CPQ runtime client token.

    The ServiceNow CPQ runtime client token facilitates authentication for communications from Salesforce to ServiceNow CPQ.

    1.  Create a runtime client token in ServiceNow CPQ.

        For steps, see [Set up a runtime client](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-set-up-a-runtime-client.md).

    2.  In ServiceNow CPQ Admin, enable the TRANSACTION permission on the runtime client.

    3.  Add the URL of the ServiceNow CPQ environment as an origin of the runtime client token.

        For example, the runtime client token for `https://test-txn.test02.logik.io` must have an origin of `https://test-txn.test02.logik.io`.

    4.  Add a valid user ID that is recognized by the corresponding Salesforce environment.

        When a runtime client token includes TRANSACTION, a user must be included.

        \[Omitted image "cpq-salesforce-edit-runtime-client.png"\] Alt text: Edit runtime client

    5.  Verify that the user has permission to perform the Create Transaction event.

    6.  Copy the runtime client token to your local clipboard.

        You paste the token in Salesforce in the next step.

4.  Install the ServiceNow CPQ Transaction Runtime Token in Salesforce.

    1.  From the Salesforce App Launcher, search for and open **Logik.io Admin Custom Settings**.

    2.  Select **Set** next to the **Runtime Client Token** field to make the field editable.

    3.  Paste the token from ServiceNow CPQ into the editable field.

    4.  Select **Save**.

        **Note:** The runtime client token isn’t displayed on the Admin Custom Settings page after it’s been saved.

5.  Update the Opportunity layout in Salesforce to open Transaction Manager.

    1.  In Salesforce, select the gear icon in the top right corner.

    2.  Navigate to **Setup** &gt; **Object Manager** &gt; **Opportunity** &gt; **Page Layouts**.

    3.  Select the page layout to edit.

        If you have multiple layouts, choose the one associated with the relevant record type or user profiles.

        \[Omitted image "cpq-salesforce-opp-layout-1.jpg"\] Alt text: Page layouts screen

    4.  Scroll down in the layout editor until you see the **Related Lists** section.

        \[Omitted image "cpq-salesforce-opp-layout-2.jpg"\] Alt text: Page layouts screen

    5.  Drag the Transactions object from the list of available related lists on the top palette to the desired position in the **Related Lists** section.

        \[Omitted image "cpq-salesforce-transactions-obj.gif"\] Alt text: Transactions screen

    6.  Select the wrench icon for the Transaction object to open the properties for the related list.

        \[Omitted image "cpq-salesforce-transactions-obj-wrench.png"\] Alt text: Related List Properties

    7.  In the **Selected Fields** section, select the **Edit Transaction** field from the **Available Fields** column.

    8.  Select **Add** to move the field to the **Selected Fields** column.

    9.  Rearrange the fields as needed.

    10. Select **OK** to save the changes.

        \[Omitted image "cpq-salesforce-related-lists-properties.png"\] Alt text: Transactions screen

    11. Select **Save** in the top left corner.

    12. To test the updated layout, navigate to an Opportunity record as an end user \(on the buyside of Salesforce\).

    The transaction related list appears on the page, and the **Edit Transaction** link is visible and functional.

    If the transaction button is missing from the buyside opportunity detail page, follow these steps.

    1.  In the top right corner of the page, select the gear icon, and then select **Edit Page**.

        The Lightning App Builder opens for the Opportunity record page.

        \[Omitted image "cpq-txn-mgr-troubleshooting-1.jpg"\] Alt text: Edit page option

    2.  Select the Related Lists component of the page, and in the **Assign Page Layouts** section, find the name of the page layout currently assigned.

        In the image, the correct layout is indicated with the word "\(previewed\)."

        \[Omitted image "cpq-txn-mgr-troubleshooting-2.jpg"\] Alt text: menu

    3.  Select the previewed layout and repeat substeps d through k of this step.
    4.  On the buyside, navigate to an opportunity record, and check the **Related Lists** section to confirm that the transaction object appears.
    5.  Select the arrow, and create a new transaction to validate that the **Edit Transaction \(EditLink\_\_c\)** field is available.

        \[Omitted image "cpq-txn-mgr-troubleshooting-3.jpg"\] Alt text: Troubleshooting

        \[Omitted image "cpq-txn-mgr-troubleshooting-4.jpg"\] Alt text: troubleshooting

6.  Set up custom field mappings in Salesforce.

    When a new ServiceNow CPQ transaction record is initiated in ServiceNow CPQ, it can be helpful to transfer essential data from the Salesforce transaction record. Field mappings copy \(or "twin"\) information from a field in Salesforce to a field in ServiceNow CPQ, or vice versa, during the transaction creation flow. As an example, it is common for the administrator to twin the value held in **LGK\_\_OpportunityId\_\_c** to the corresponding ServiceNow CPQ transaction field, **txn.opportunity.id**.

    1.  In Salesforce, go to Setup.

    2.  In the Quick Find bar, search for `Custom Metadata Types`.

    3.  In the search results, under Custom Code, select **Custom Metadata**.

        \[Omitted image "cpq-salesforce-custom-meta-types.jpg"\] Alt text: Home page

    4.  Locate **Logik.io Transaction Field Mapping** in the list of custom metadata types, and select the **Manage Records** link next to it.

        The existing field mappings appear.

        \[Omitted image "cpq-salesforce-custom-meta-types-all.png"\] Alt text: Metadata types

    5.  Select **New**.

    6.  Fill out the required details.

        Source fields:

        -   **Environment**

            The source of the field value.

            -   **Salesforce** for fields originating in Salesforce.

            -   **Logik** for fields originating in ServiceNow CPQ.

        -   **Object**

            `Transaction`

        -   **Field**

            The field name.

            -   For Salesforce fields, include the `__c` suffix \(for example, `CustomField__c`\). The exact field names are in **Salesforce** &gt; **Setup** &gt; **Object Manager** &gt; **Transaction** &gt; **Fields** and relationships.

                \[Omitted image "cpq-salesforce-fields-relationships.jpeg"\] Alt text: Field relationship

            -   For ServiceNow CPQ fields, include prefixes such as `txn.` or `txn.line.` to denote the field \(for example, `txn.TotalAmount`\). Use the exact field variable names from **Admin** &gt; **Transaction** &gt; **Associated Fields**.

                \[Omitted image "cpq-txn-mgr-assoc-fields.jpeg"\] Alt text: Transactions

        Target fields:

        -   **Environment**

            Where the field value should be updated \(Salesforce or ServiceNow CPQ\).

        -   **Field**

            The field name of the target in the same format \(for example, Salesforce fields with `__c` or ServiceNow CPQ fields with `txn.` prefixes\).

            \[Omitted image "cpq-salesforce-custom-meta-types-mapping.jpeg"\] Alt text: Metadata screen

    7.  Select **Save**.

    **Note:**

    -   A field mapping record is included as a reference. This cannot be deleted, but its source and target details can be edited. Verify that your custom added field record matches it.
    -   If you are uninstalling the managed package, any created records for new custom fields must be deleted first.
7.  Activate Transaction Line to Opportunity Line syncing and asset flows in Salesforce.

    **Note:** By default, the following flows are active:

    -   Logik.ai Copy Transaction
    -   Logik.ai Create Transaction \(Record Trigger\)
    -   Logik.ai Create Transaction \(Screen\)
    Opportunity line syncing is applied only to the transaction assigned to the Primary Transaction opportunity field.

    1.  From Salesforce Setup Home, search for `Flows`.

    2.  Select **Process Automation** &gt; **Flows**.

    3.  Search for each of the following flows.

        -   Logik.io Opportunity Line Sync \(Upsert\)
        -   Logik.io Opportunity Line Sync \(Delete\)
        -   Logik.io Primary Transaction Change
    4.  Activate the most recent version of each of the three flows, either from the drop-down menu or from the Flow Builder.

    -   To activate a flow from the drop-down menu:
        1.  Select the arrow to the right of the flow name.

            \[Omitted image "cpq-txn-mgr-asset-flows-1.jpg"\] Alt text: Details list

        2.  Select **View Details and Versions**.
        3.  Select **Activate** for the most recent version of the flow.

            \[Omitted image "cpq-txn-mgr-asset-flows-2.jpg"\] Alt text: Flow versions

    -   To activate a flow from the Flow Builder:
        1.  Select the flow name to open it in the Flow Builder.

            \[Omitted image "cpq-txn-mgr-asset-flows-3.jpg"\] Alt text: Flowbuilder

        2.  Select **Activate** at the top right of the Flow Builder.

            \[Omitted image "cpq-txn-mgr-asset-flows-4.jpg"\] Alt text: workflow

    All the flows are in active status.


## Result

End users can now launch a ServiceNow CPQ transaction from Salesforce.

-   **Create a transaction record in Salesforce**

    There are several ways for the end user to initiate a ServiceNow CPQ transaction in Salesforce. The most common flow starts on the Opportunity record.

    1.  From an Opportunity record, select the arrow in the transaction's related list, and then select **New**.

        \[Omitted image "cpq-salesforce-create-transaction-record-1.png"\] Alt text: Sales console

    2.  In the new transaction, which opens with the **Opportunity** field populated, fill in **Account**, **Primary Contact**, and any optional fields, and then select **Save**.

        \[Omitted image "cpq-salesforce-create-transaction-record-2.png"\] Alt text: New transaction

    3.  A record-triggered flow in the managed package creates a new transaction in ServiceNow CPQ. The UUID of the new ServiceNow CPQ transaction record updates in Salesforce \(**LGK\_\_TransactionUUID\_\_c**\). If the transaction ID does not appear immediately, refreshing the browser usually corrects the anomaly.

        \[Omitted image "cpq-salesforce-create-transaction-record-3.png"\] Alt text: Transaction details

        If the **Transaction Id** field remains unpopulated after a browser refresh, see the troubleshooting information that follows.

-   **Edit a transaction**

    From a Salesforce transaction \(or a transaction related list\), Transaction Manager can be launched using either the **Edit Transaction** button on the transaction detail page or the link available via the **Edit Transaction** field. This loads a ServiceNow CPQ transaction based on the **Transaction Id** field in the Salesforce record.

    Transaction Manager loads in an iFrame, replacing the current subtab in Salesforce.

    **Note:** Salesforce's classic UI is not supported.

-   **Copy Transaction**

    By selecting the **Clone** button on the Salesforce transaction record, users can call a ServiceNow CPQ Copy event to recreate the transaction and lines in Transaction Manager. This action is based on the transaction ID on the header record in Salesforce and results in a cloned transaction record.

    **Note:** Cloning a transaction from Salesforce does not automatically make copies of the affiliated line records to the new transactions. To clone the lines to the new transaction, launch the new \(cloned\) transaction record in Transaction Manager, and initiate a Salesforce sync.


If ServiceNow CPQ fails to launch with a `Transaction with id ‘null’ could not be found` error, the creation of a new ServiceNow CPQ transaction record, initiated via API call from Salesforce, has failed.

\[Omitted image "cpq-txn-mgr-null-id-error.jpeg"\] Alt text: Error message

This failure usually occurs due to one of two reasons:

-   The Transaction runtime token is incorrectly set up or has expired. Review the step to set up the ServiceNow CPQ runtime client token earlier in this task.
-   The user creating the ServiceNow CPQ transaction record from the Salesforce UI does not have permission to do so.

To troubleshoot permissions errors, follow these steps.

1.  In Transaction Administration, select **Personas**.
2.  In the list of personas, observe which persona is labeled DEFAULT. By default, all new users are assigned this persona. In this example, "Sales Rep" is the default persona.
3.  Open each persona record and find your user name. The user you are debugging should only be visible in one persona. Once you find the appropriate persona, note the view that manages this persona’s access. In the example, the user is among the listed user names in the Sales Rep persona. This persona’s access is managed by the "sales" view.
4.  Open the view that manages the persona’s access. In our example, the view is named "sales". To open the view, in ServiceNow CPQ Transaction Admin Home, go to Views, and then select the managing view.
5.  On the view detail page, select **Access**, select **Events**, and search for `createTransaction`. In the initial stage, the create transaction event \(varname: createTransaction\) must be set to **Active**.

To sum up: for any given user, the administrator must manage the items in the following table.

<table id="table_o1w_3kp_ghc"><thead><tr><th>

Issue

</th><th>

Correction

</th></tr></thead><tbody><tr><td>

User persona assignment

</td><td>

Navigate to **Personas** in ServiceNow CPQ Transaction Admin, and select a persona record.

 -   To add a user to a persona, select **+ Associate Users**.
-   To remove a user from a persona, select a user name, and then select **Remove Selected**.

</td></tr><tr><td>

Persona view assignment

</td><td>

In ServiceNow CPQ Transaction Admin, go to **Views**, select a view record, and then select **Associated Personas**.

</td></tr><tr><td>

View: access to each event, per stage

</td><td>

To administer access in a less precise way, go to Events in ServiceNow CPQ Transaction Admin, select the **Create Transaction** event, select **Edit Event Access**, and set the event access to Active. By default, the event is active across all stages and views.

</td></tr></tbody>
</table>