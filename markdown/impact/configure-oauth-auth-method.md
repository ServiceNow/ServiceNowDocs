---
title: Configure the OAuth authentication method
description: Set up OAuth authentication for instance-to-instance Scan Engine integrations using several stages, an integration user account, an OAuth2 configuration record, and provider and client application registries.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/impact/configure-oauth-auth-method.html
release: brazil
topic_type: task
last_updated: "2026-10-28"
reading_time_minutes: 8
breadcrumb: [Register your instance in My SN Instances, Scan Engine integrations, Activate Scan Engine and review settings, Guided Setup \(Legacy\), Configuring Impact, Impact]
---

# Configure the OAuth authentication method

Set up OAuth authentication for instance-to-instance Scan Engine integrations using several stages, an integration user account, an OAuth2 configuration record, and provider and client application registries.

## About this task

A development and production pair is the simplest integration stack. Most organizations run more non-production instances, such as development, QA, and test. Only one instance in the stack can be designated Production. In that case, every instance in the stack needs an OAuth provider registry and an OAuth client registry for each instance. You export those records to every instance.

<table><thead><tr><th>

Instance

</th><th>

Records required

</th></tr></thead><tbody><tr><td>

Production

</td><td>

A My SN Instances record for itself, marked Production, and one for each non-production instance it communicates with.

</td></tr><tr><td>

Each non-production instance

</td><td>

A My SN Instances record for itself, marked Development or Test, and one for production.

</td></tr><tr><td>

Every instance in the stack

</td><td>

-   An integration user, and an OAuth provider registry and an OAuth client registry for each instance in the stack.
-   Export both records to every instance.
-   In a stack of development, test, and production, each instance has six OAuth registry records, one provider and one client for each instance.

</td></tr></tbody>
</table>**Important:**

Export/import steps: Complete each stage on every instance in the integration, export the records from that stage to every other instance, and then move on to the next stage. Importing records causes KMF to re-encrypt password fields with the key of the receiving instance, so you overwrite those values after each import.

To export and import a record between instances, use the following procedure.

1.  Select and hold, or right-click, the form header of the record and select **Export** &gt; **XML**.
2.  On every other instance in the integration, navigate to the list for that record type.
3.  Import the XML file, using **Import XML**.

OAuth requires a minimum of one provider record and two client records per connection direction. The provider is created on the instance that receives connections \(typically Production\). The client is created on the initiating instance \(typically Development\) and must also be present on the provider instance. Because connections flow in both directions, every instance acts as the provider for the connections it receives. The stages that follow start on the development instance and repeat on every additional instance, so each instance ends up with its own provider.

**Note:**

ServiceNow platform UI labels the outbound client record as consumer. This documentation uses the term client to align with standard OAuth terminology. The **OAuth API endpoint for clients** registry type is deprecated. Use **Connect to a third-party OAuth Provider** instead.

## Before you begin

Role required: Scan Engine Admin \(sn\_se.scan\_engine\_admin\).

## Procedure

1.  Complete Stage 1: Confirm the integration user account.

    1.  Confirm the account exists in every instance in the integration, has the required roles assigned, and the account password is recorded in a secure location for later use.

        If the account has not been created yet, complete [Create an integration user account](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/task-create-integration-user.md) before continuing.

    2.  Grant KMF access to your setup user on every instance that receives imported records, using [Grant Key Management Framework access on an instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/complete-kmf-access.md).

        Complete the steps in that task before you continue.

2.  Complete Stage 2: Create an OAuth2 configuration record in the development instance.

    1.  Navigate to `sys_auth_profile_oauth2.list` and select **New**.

        If the username and password fields aren't visible, customize the form to display them, or set the values from the list view avoid customizing the form.

    2.  Populate the **Name**, **Application** scope \(Scan Engine\), **Username** \(matching the integration user ID\), and **Password** fields.

        The password must also match the password set for the integration user.

    3.  Select **Submit**.

    4.  Export the OAuth user profile record from this instance and import it into every other instance, using the export-import steps.

        Import it on the `sys_auth_profile_oauth2.list` list.

    5.  On each instance that received the record, switch the application scope to **Scan Engine**.

    6.  Overwrite the **Password** field with the integration account password, and select **Save**.

        If the **Username** and **Password** fields are not visible, configure the form to display them, or set the values from the list view. When prompted whether to edit in Scan Engine or Global scope, select **Global** for the form configuration only.

3.  Complete Stage 3: Configure the provider on the development instance.

    1.  Set the Application scope to **Scan Engine**.

    2.  Navigate to **ALL** &gt; **System OAuth** &gt; **Inbound Integrations** &gt; **New integration**.

    3.  Select **Resource Owner Password Credential Grant**.

    4.  Complete only the fields in the following table.

        |Field|Value|
        |-----|-----|
        |Name|OAuth Client Dev for the development instance. On additional instances, name the record for that instance, for example, `OAuth Client Prod`.|
        |Provider Name|This field is required. Enter any value, for example, `Scan Engine`.|
        |Client ID|Auto-generated. Note the value of this field for later use.|
        |Client secret|Enter the password used for the integration account for alignment purposes. The client secret must be at least 32 characters.|
        |Comments|Leave empty.|
        |Active|True|
        |Auth scope|**useraccount**|
        |Advanced options \(optional\): Token Format|**Opaque**|

    5.  Select **Save**.

    6.  Export the OAuth client record from this instance.

    7.  Import the OAuth client record on every other instance in the integration.

        Import it on the **Application Registry** list.

    8.  On each instance that receives the record, navigate to **All** &gt; **System OAuth** &gt; **Application Registry**, open the imported OAuth client record, and unlock the **Client Secret** field to overwrite it with the integration account password.

    9.  Select **Save**.

    10. Repeat this stage, including the export and import, on every additional instance in the integration, such as production.

4.  Complete Stage 4: Create the OAuth provider application registry.

    1.  Navigate to **ALL** &gt; **System OAuth** &gt; **Application Registry** &gt; **New**.

    2.  Select **Connect to an OAuth Provider \(simplified\)- Outbound** and complete the entry as follows.

        |Field|Value|
        |-----|-----|
        |Name|OAuth Provider Dev On additional instances, name the record for that instance, for example, `OAuth Provider Prod`.|
        |Client ID|Enter or paste the client id from the Resource Owner Password Credential Grant step in Stage 3 on the same instance.|
        |Client Secret|Enter the same password from the client integration account.|
        |Default Grant Type|Resource Owner Password Credentials|
        |Authorization URL|N/A|
        |Redirect URL|Select the redirect URL. Example: https://instancename.service-now.com/oauth\_redirect.do|
        |Token URL|Use the redirect URL with a suffix of "token", Ex: https://instancename.service-now.com/oauth\_token.do|

    3.  Select **Save**.

        \[Omitted image "scan-engine-oauth-client-record.png"\] Alt text: OAuth Provider Dev record.

    4.  For the OAuthAPI Script, select **OAuthUtil**.

    5.  Select **Save**.

    6.  Export the OAuth provider record from this instance and import it into every other instance, using the [export and import procedure](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/configure-oauth-auth-method.md).

    7.  On each instance that received the record, navigate to **All** &gt; **System OAuth** &gt; **Application Registry**, open the imported OAuth provider record, unlock the **Client Secret** field, overwrite it with the integration account password, and select **Save**.

    8.  Repeat this stage, including the export and import, on every additional instance in the integration, such as production.

5.  Complete Stage 5: Set up the SN instances.

    1.  Navigate to **All** &gt; **Scan Engine** &gt; **My SN Instances**.

        If the My SN Instances record for this instance has not been created yet, complete [Register your instance in My SN Instances](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/register-your-instance.md) before continuing.

    2.  Navigate to `sys_auth_profile_oauth2.list`, select **New**, and set the application scope to **Scan Engine** to create the OAuth user profile.

        Use the same name, username, and password as the integration account you created earlier, and then select **Submit**.

    3.  Open the existing instance record and configure the OAuth-specific fields as follows.

        |Field|Value|
        |-----|-----|
        |Authentication Type|OAuth|
        |OAuth Application Registry|OAuth Provider Dev On additional instances, select the provider record for that instance, for example, `OAuth Provider Prod`.|
        |OAuth User Profile|Select the OAuth user profile created in the previous step.|

    4.  Select **Submit**.

    5.  Export the My SN Instances record from this instance and import it into every other instance, using the [export and import procedure](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/configure-oauth-auth-method.md).

        Export and import the record rather than creating it individually, because the system IDs must match for a valid configuration.

    6.  Repeat this stage, including the export and import, on every additional instance in the integration, such as production.

6.  Complete Stage 6: Validate the connection.

    1.  On every instance, complete the KMF module access policy steps in [Grant Key Management Framework access on an instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/complete-kmf-access.md), including the step that sets the Scan Engine script include to Track.

        The connection from the development instance does not validate until production is also set up. Complete Stages 2 through 5 on every instance before you validate.

    2.  Save the record, then select **Validate Connection**.

        Connection Status updates to `Connection Valid`.

        **Important:** If the Connection status returns an error that the user is not set up on the target instance, refer to the Key Management Framework setup step in [Validate your instance connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/validate-instance-connection.md)

    3.  Repeat this stage for every My SN Instances record on every instance in the integration.


## Result

Every instance in the integration has validated My SN Instances records in each direction. Definition synchronization, update set summary synchronization, and exception reason synchronization are now available.

## What to do next

-   [Definitions integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/definitions-integrations.md)
-   [Exception reason integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/exception-reason-integration.md)
-   [User story integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/user-story-integration-properties.md)
-   [Deployment and synchronization integrations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/deployment-sync-integrations.md)

**Parent Topic:**[Register your instance in My SN Instances](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/register-your-instance.md)

