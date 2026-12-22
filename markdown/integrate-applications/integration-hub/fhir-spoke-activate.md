---
title: Activate the HL7 FHIR Spoke
description: Install the HL7 FHIR Spoke from the ServiceNow Store so that the HL7 FHIR Spoke actions are available in Workflow Studio.Add an HL7 FHIR Spoke stream action to a flow to search a FHIR resource and process each matching record as it streams in, with pagination handled automatically by the spoke.Connect the HL7 FHIR Spoke to your Epic FHIR R4 environment by using OAuth 2.0 backend services authentication, so that the spoke actions can read provider-directory data from Epic.On your workstation, generate an RSA key pair, package the private key in a Java KeyStore \(JKS\) file to upload to your instance, and extract the public key values that Epic uses to verify the JWT signature.Create a scripted REST API that publishes your public key as a JSON Web Key Set \(JWKS\), so that Epic can verify the JWTs that your instance signs.Register your instance with Epic as a backend systems client by using your JWKS URL, and get the client ID and endpoint URLs that you need to configure the connection.Upload the Java KeyStore \(JKS\) file that contains your private key to your instance, so that the instance can sign JWTs for Epic.Create a JWT signing key that connects your uploaded keystore to the key ID and password, so that the JWT provider can sign tokens for Epic.Create a JWT provider that defines how your instance signs the JWT it sends to Epic and which claims the JWT contains.Create an application registry for Epic so that your instance requests access tokens from Epic by using a signed JWT instead of a client secret.Create an OAuth 2.0 credential that uses the Epic OAuth entity profile, so that the HTTP connection can get access tokens from Epic.Add an HTTP connection to the HL7 FHIR connection and credential alias, so that the spoke actions send requests to your Epic FHIR R4 endpoint with the Epic credential.Test the spoke actions against your Epic environment and check the outbound requests to confirm that the connection works.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/integration-hub/fhir-spoke-activate.html
release: brazil
product: Integration Hub
classification: integration-hub
topic_type: task
last_updated: "2026-11-16"
reading_time_minutes: 23
keywords: [activate, install, plugins, data stream, pagination, Flow Designer, FHIR search]
breadcrumb: [HL7 FHIR Spoke, Integration Hub spokes, Build integrations, Integration Hub, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
solution_area: Data and Analytics
solution_area_id: SOLU028
solution_area: Data and Analytics
solution_area_id: SOLU028
solution_area: Data and Analytics
solution_area_id: SOLU028
solution_area: Data and Analytics
solution_area_id: SOLU028
solution_area: Data and Analytics
solution_area_id: SOLU028
solution_area: Data and Analytics
solution_area_id: SOLU028
solution_area: Data and Analytics
solution_area_id: SOLU028
solution_area: Data and Analytics
solution_area_id: SOLU028
solution_area: Data and Analytics
solution_area_id: SOLU028
solution_area: Data and Analytics
solution_area_id: SOLU028
solution_area: Data and Analytics
solution_area_id: SOLU028
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Activate the HL7 FHIR Spoke

Install the HL7 FHIR Spoke from the ServiceNow Store so that the HL7 FHIR Spoke actions are available in Workflow Studio.

## Before you begin

Role required: admin

The spoke installs its dependent plugins, `com.glide.hub.integrations` and `com.glide.hub.action_type.datastream`, automatically.

## About this task

The HL7 FHIR Spoke plugin has the scope name `sn_hl7_fhir_spoke`.

HL7 FHIR Spoke is distributed as a scoped application in the ServiceNow Store. After you install it, the look-up and stream actions appear in the Workflow Studio action picker under the four FHIR Integration Hub categories.

## Procedure

1.  Request the HL7 FHIR Spoke application from the ServiceNow Store and install it on your instance.

    Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

2.  In Workflow Studio, create or open a flow, add an action step, and confirm that the FHIR actions appear under the Organization Management, Location Management, Practitioner Management, and PractitionerRole Management categories.


## Result

The HL7 FHIR Spoke is installed and its actions are available to flow authors. Before the actions can read from a FHIR server, connect the spoke to your Epic environment. See [Connect the HL7 FHIR Spoke to Epic](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/fhir-spoke-activate.md).

## Add a FHIR stream action to a flow

Add an HL7 FHIR Spoke stream action to a flow to search a FHIR resource and process each matching record as it streams in, with pagination handled automatically by the spoke.

### Before you begin

Role required: a Workflow Studio authoring role, such as `flow_designer`.

The HL7 FHIR Spoke must be connected to Epic. See [Connect the HL7 FHIR Spoke to Epic](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/fhir-spoke-activate.md).

### About this task

Stream actions use the data stream action template, which retrieves results page by page. You process the streamed items inside a "For Each" flow logic block so that the flow handles each resource without buffering the entire result set.

### Procedure

1.  In Workflow Studio, open your flow or subflow and add an action step.

2.  Search for the stream action for the resource you want — for example, **Look up Organizations Stream** — and add it to the flow.

3.  Set the required **Page size** input.

    Page size controls how many resources the spoke requests per FHIR page. The spoke continues to request pages until the FHIR server returns no `next` link.

4.  Set any optional FHIR R4 search parameters to filter the results — for example, **name** or **active**. Epic requires at least one search parameter.

    For the full set of search parameters per resource, see [HL7 FHIR Spoke actions reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/fhir-spoke-actions.md).

5.  Add a **For Each** flow logic block that iterates over the action's stream output.

6.  Inside the loop, map the resource data pills into your downstream steps — for example, to create or update records in your application.

7.  After the loop, check the action's **status code**, **error code**, and **error message** outputs to detect transport failures.


## Connect the HL7 FHIR Spoke to Epic

Connect the HL7 FHIR Spoke to your Epic FHIR R4 environment by using OAuth 2.0 backend services authentication, so that the spoke actions can read provider-directory data from Epic.

These steps apply to Epic only. Connections to other FHIR servers aren't covered. If you use another EMR system, work with that system's team to set up the OAuth connection.

### How the connection works

Epic backend systems apps don't use a client secret. Instead, your instance proves its identity with a signed token:

-   Your instance signs a JSON Web Token \(JWT\) with a private key that's stored in a keystore on the instance.
-   Your instance sends the signed JWT to Epic's OAuth token endpoint.
-   Epic gets your public key from a JSON Web Key Set \(JWKS\) endpoint that you publish on your instance, and uses it to verify the JWT signature.
-   Epic returns an access token. The spoke actions send the token with each FHIR request.

### Where you do each task

|Task|Where|
|----|-----|
|[Generate a signing key pair for Epic](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/fhir-spoke-activate.md)|Your workstation \(terminal\)|
|[Publish a JWKS endpoint on your instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/fhir-spoke-activate.md)|Your instance|
|[Register a backend systems app with Epic](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/fhir-spoke-activate.md)|Epic, or your organization's Epic team|
|Upload the signing keystore, then create the JWT signing key, JWT provider, OAuth provider, OAuth 2.0 credential, and HTTP connection|Your instance|
|[Verify the connection to Epic](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/fhir-spoke-activate.md)|Your instance|

### Before you begin

-   Install the HL7 FHIR Spoke \(`sn_hl7_fhir_spoke`\) on your instance.
-   Make sure you have the admin role on the instance.
-   Get access to register a backend systems app with Epic, either through Epic's developer site or through your organization's Epic team. If you don't manage your organization's Epic account, work with the person who does.
-   Install OpenSSL, Java keytool \(included with any JDK\), and Node.js on your workstation. On Windows, you can use Windows Subsystem for Linux \(WSL\).
-   Make sure your instance can be reached from the public internet over HTTPS. Epic must reach the JWKS endpoint on your instance. If your instance restricts inbound IP addresses, allow Epic's addresses.
-   Get the FHIR R4 base URL and the OAuth token URL for your Epic environment. If you don't know them, you can find them as part of registering with Epic.

**Important:** Follow each step exactly. Several values must match across records, including the key ID, the keystore password, and the Epic client ID. A mismatch causes Epic to reject the token request. Epic environments can differ by organization. If the connection still fails after you complete every step, contact your Epic team.

### Generate a signing key pair for Epic

On your workstation, generate an RSA key pair, package the private key in a Java KeyStore \(JKS\) file to upload to your instance, and extract the public key values that Epic uses to verify the JWT signature.

#### Before you begin

OpenSSL, Java keytool, and Node.js must be installed on your workstation.

#### About this task

You run these commands in a terminal on your workstation. Each command creates a file that a later command or task uses. Run all commands from the same folder.

**Important:** Use one strong password for every password in these commands. You enter the same password again when you upload the keystore and when you create the JWT signing key. Replace each `<password>` placeholder with that password.

**Note:** Copy the commands exactly as written. Some editors and document viewers replace straight quotation marks with curly quotation marks, which causes the commands to fail. If a command returns an unexpected option error, retype the quotation marks.

#### Procedure

1.  Generate a 2048-bit RSA private key.

    ```
    openssl genrsa -out epic-fhir-private.pem 2048
    ```

2.  Extract the public key from the private key.

    ```
    openssl rsa -in epic-fhir-private.pem -pubout -out epic-fhir-public.pem
    ```

3.  Create a self-signed X.509 certificate for the private key.

    ```
    openssl req -new -x509 -key epic-fhir-private.pem \
      -out epic-fhir-cert.pem \
      -days 365 \
      -subj "/CN=ServiceNow HL7 FHIR Spoke/O=<your-organization>/C=US"
    ```

    Replace `<your-organization>` with your organization's name. The certificate is valid for 365 days.

4.  Package the private key and certificate into a PKCS12 keystore.

    ```
    openssl pkcs12 -export \
      -inkey epic-fhir-private.pem \
      -in epic-fhir-cert.pem \
      -out epic-fhir-keystore.p12 \
      -name "epic-fhir-key" \
      -password pass:<password>
    ```

    The `-name` value is the key alias. It's also the key ID that you publish in the JWKS endpoint and enter in the JWT signing key. If you use a different value than `epic-fhir-key`, use your value everywhere the key ID appears.

5.  Convert the PKCS12 keystore to a Java KeyStore \(JKS\).

    ```
    keytool -importkeystore \
      -srckeystore epic-fhir-keystore.p12 \
      -srcstoretype PKCS12 \
      -srcstorepass '<password>' \
      -destkeystore epic-fhir-keystore.jks \
      -deststoretype JKS \
      -deststorepass '<password>' \
      -destkeypass '<password>'
    ```

    The command displays a warning that recommends migrating to PKCS12. Ignore the warning. The instance requires the JKS format for JWT signing.

6.  Confirm the key alias and password.

    ```
    keytool -list -keystore epic-fhir-keystore.jks -storepass '<password>'
    ```

7.  Extract the public key in JSON Web Key \(JWK\) format.

    ```
    node -e '
    const fs = require("fs");
    const crypto = require("crypto");
    const pem = fs.readFileSync("epic-fhir-public.pem", "utf8");
    const jwk = crypto.createPublicKey(pem).export({ format: "jwk" });
    console.log(JSON.stringify(jwk, null, 2));
    '
    ```

    The output contains the values `kty`, `n`, and `e`. Copy the `n` and `e` values. You paste them into the JWKS endpoint script in the next task.


#### Result

You have the `epic-fhir-keystore.jks` file, its password, and the `n` and `e` values of your public key.

**Note:** The keystore contains your private signing key. Store the keystore file and its password in a secure location, such as your organization's secrets vault, and delete the working copies from your workstation after you upload the keystore to your instance.

### Publish a JWKS endpoint on your instance

Create a scripted REST API that publishes your public key as a JSON Web Key Set \(JWKS\), so that Epic can verify the JWTs that your instance signs.

#### Before you begin

Role required: admin

You need the `n` and `e` values of your public key. See [Generate a signing key pair for Epic](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/fhir-spoke-activate.md).

#### About this task

Epic backend systems apps require a JWKS URL. Epic doesn't accept an uploaded public key file. During each token request, Epic calls the JWKS URL, finds your public key by its key ID, and verifies the JWT signature. Epic calls the URL without signing in, so the endpoint must not require authentication. The endpoint exposes only your public key.

#### Procedure

1.  Navigate to **All** &gt; **System Web Services** &gt; **Scripted Web Services** &gt; **Scripted REST APIs**.

2.  Select **New**.

3.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Name of the API. For example, `Epic FHIR JWKS`.|
    |API ID|Identifier used in the endpoint URL. For example, `epic_fhir_jwks`.|
    |API namespace|Read-only. Make a note of the value. It's part of the endpoint URL.|
    |Default ACLs|Select **Scripted REST External Default**.|

4.  Select **Submit**.

5.  Open the API record that you created.

6.  In the **Resources** related list, select **New**.

7.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Name of the resource. For example, `jwks`.|
    |HTTP method|Select **GET**.|
    |Relative path|Path of the resource. For example, `/jwks`.|
    |Requires authentication|On the **Security** tab, clear the check box. Epic calls the endpoint without signing in. When you clear it, the **Requires ACL authorization** check box is hidden.|

    \[Omitted image "jwks-security.png"\] Alt text: Scripted REST resource form, Security tab, with Requires authentication cleared

8.  In the **Script** field, replace the default script with the following script.

    ```
    (function process(request, response) {
      response.setContentType("application/json");
      response.setStatus(200);
      var writer = response.getStreamWriter();
      writer.writeString('{"keys":[{"kty":"RSA","use":"sig","alg":"RS384","kid":"epic-fhir-key","n":"<your-n-value>","e":"<your-e-value>"}]}');
    })(request, response);
    ```

    Replace `<your-n-value>` and `<your-e-value>` with the `n` and `e` values of your public key. If you used a key alias other than `epic-fhir-key`, replace the `kid` value with your key alias. Don't change the `alg` value.

9.  Select **Submit**.

10. Confirm that the endpoint returns your public key. In a private \(incognito\) browser window, open the JWKS URL:

    ```
    https://<instance-name>.service-now.com/api/<api-namespace>/<api-id>/jwks
    ```

    The endpoint returns JSON that contains your `kid`, `n`, and `e` values, and an `alg` value of `RS384`. The algorithm must match the signing algorithm that you give Epic and select on the JWT signing key.

    **Note:** If a sign-in page opens instead of JSON, the resource still requires authentication. Clear the **Requires authentication** check box on the resource's **Security** tab.


#### Result

Your JWKS URL is ready to give to Epic.

### Register a backend systems app with Epic

Register your instance with Epic as a backend systems client by using your JWKS URL, and get the client ID and endpoint URLs that you need to configure the connection.

#### Before you begin

You need your JWKS URL. See [Publish a JWKS endpoint on your instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/fhir-spoke-activate.md).

#### About this task

You do this task with Epic, not on your instance. How you register depends on your organization's relationship with Epic. If you don't manage your organization's Epic account, work with your organization's Epic contact.

#### Procedure

1.  Register a backend systems app with Epic and give Epic the following details.

    |Detail|Value|
    |------|-----|
    |JWKS URL|Your JWKS URL|
    |Signing algorithm|`RS384`|
    |Key ID|Your key alias. For example, `epic-fhir-key`.|
    |Scopes|`system/Location.read`, `system/Organization.read`, `system/Practitioner.read`, `system/PractitionerRole.read`|
    |App type|Backend systems \(server-to-server access with no user context\)|

    **Note:** Some Epic environments need the app to be set up differently, for example with user context. In that case, the token request succeeds after you complete these tasks, but the spoke actions don't return data. Work with Epic to set up the app for your environment.

    How you register depends on your relationship with Epic:

    -   If you register through Epic's developer site, create the app with the **Backend Systems** audience and paste your JWKS URL into the **Non-Production JWK Set URL** field for a non-production app, or the **Production JWK Set URL** field for a production app. Don't upload a public key file.
    -   If your organization works directly with Epic, send your JWKS URL and the scope list to your Epic implementation team.
    **Note:** Epic manages which scopes the app is granted, on the app registration. You don't configure scopes on your instance. If a token request later fails with an `invalid_scope` error, ask Epic to enable the missing scope on the registration.

2.  Record the client ID that Epic returns for the app.

    The client ID is a UUID, for example, `01d45221-b85a-40cf-a32e-e03e9c9866c6`. Epic backend systems apps don't use a client secret.

3.  Get the FHIR R4 base URL and the OAuth token URL for your Epic environment.

    For example, in Epic's public sandbox environment:

    -   FHIR R4 base URL: `https://fhir.epic.com/interconnect-fhir-oauth/api/FHIR/R4`
    -   OAuth token URL: `https://fhir.epic.com/interconnect-fhir-oauth/oauth2/token`
4.  If you aren't sure of the URLs, check them against your Epic environment.

    To find the token URL, request the SMART configuration document from your FHIR base URL. The `token_endpoint` value is your OAuth token URL.

    ```
    curl -s <fhir-base-url>/.well-known/smart-configuration
    ```

    To confirm the FHIR base URL, request the server metadata. If the response is JSON with a `fhirVersion` value, the base URL is correct. If the response is HTML, the base URL is incorrect.

    ```
    curl -s "<fhir-base-url>/metadata?_format=json"
    ```

5.  Confirm that Epic can reach your JWKS URL from the public internet.


#### Result

You have the Epic client ID, the FHIR R4 base URL, and the OAuth token URL.

### Upload the signing keystore to your instance

Upload the Java KeyStore \(JKS\) file that contains your private key to your instance, so that the instance can sign JWTs for Epic.

#### Before you begin

Role required: admin

You need the `epic-fhir-keystore.jks` file and its password. See [Generate a signing key pair for Epic](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/fhir-spoke-activate.md).

#### Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Certificates**.

2.  Select **New**.

3.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Name of the keystore record. For example, `Epic FHIR signing keystore`.|
    |Type|Select **Java Key Store**.|
    |Format|Select **PEM**.|
    |Active|Select the check box.|
    |Short description|Optional. For example, `Epic FHIR OAuth RS384 signing keystore`.|
    |Warn in days to expire|Number of days before the certificate expires to send a notification. For example, `20`.|
    |Notify on expiration|Users to notify before the certificate expires.|
    |Key store password|The password that you used when you generated the keystore.|

4.  Attach the `epic-fhir-keystore.jks` file to the record.

5.  Select **Submit**, and then open the record.

6.  Select **Validate Stores/Certificates**.

    The record shows the certificate subject, issuer, and expiration date.

    **Note:** If validation fails, check that **Type** is **Java Key Store** and re-enter the keystore password. If it still fails, the file might be corrupted. Generate the keystore again and upload the new file.


#### Result

The keystore is uploaded and validated. You select it when you create the JWT signing key.

### Create a JWT signing key

Create a JWT signing key that connects your uploaded keystore to the key ID and password, so that the JWT provider can sign tokens for Epic.

#### Before you begin

Role required: admin

Upload and validate the keystore. See [Upload the signing keystore to your instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/fhir-spoke-activate.md).

#### Procedure

1.  Navigate to **All** &gt; **System OAuth** &gt; **JWT Keys**.

2.  Select **New**.

3.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Name of the JWT signing key. For example, `Epic FHIR JWT key`.|
    |Signing Keystore|Select the keystore record that you uploaded.|
    |Signing Algorithm|Select **RSA 384**.|
    |Signing Key|The password that you used when you generated the keystore.|
    |Key Id|Your key alias. For example, `epic-fhir-key`.|

    **Note:** The key ID must match the `kid` value in your JWKS endpoint. If the values differ, Epic can't find your public key and rejects the token request with an `invalid_client` error.

4.  Select **Submit**.


### Create a JWT provider for Epic

Create a JWT provider that defines how your instance signs the JWT it sends to Epic and which claims the JWT contains.

#### Before you begin

Role required: admin

You need the following:

-   The JWT signing key. See [Create a JWT signing key](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/fhir-spoke-activate.md).
-   The Epic client ID and OAuth token URL. See [Register a backend systems app with Epic](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/fhir-spoke-activate.md).

#### Procedure

1.  Navigate to **All** &gt; **System OAuth** &gt; **JWT Providers**.

2.  Select **New**.

3.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Name of the JWT provider. For example, `Epic FHIR JWT provider`.|
    |Expiry Interval \(sec\)|Enter `60`. Don't enter a value greater than `300`. Epic rejects JWTs with a lifetime longer than 5 minutes, and the token request fails with an `invalid_client` error.|
    |Signing Configuration|Select the JWT signing key that you created.|

4.  Right-click the form header and select **Save**, so that the record stays open.

5.  In the **Standard Claims** related list, set the following claims.

    |Claim|Value|
    |-----|-----|
    |`aud` \(audience\)|Your Epic OAuth token URL. For example, `https://fhir.epic.com/interconnect-fhir-oauth/oauth2/token`.|
    |`iss` \(issuer\)|Your Epic client ID|
    |`sub` \(subject\)|Your Epic client ID|

    **Note:** Epic rejects the JWT if the `aud` value doesn't exactly match its token endpoint, or if the `iss` and `sub` values don't match the client ID of the registered app.

6.  Select **Update**.


### Register Epic as an OAuth provider

Create an application registry for Epic so that your instance requests access tokens from Epic by using a signed JWT instead of a client secret.

#### Before you begin

Role required: admin

You need the following:

-   The JWT provider. See [Create a JWT provider for Epic](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/fhir-spoke-activate.md).
-   The Epic client ID and OAuth token URL.

#### Procedure

1.  Navigate to **All** &gt; **System OAuth** &gt; **Application Registry**.

2.  Select **New**.

3.  Select **Connect to a third party OAuth Provider - Outbound**.

4.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Name of the application registry. For example, `Epic FHIR backend systems`.|
    |Client ID|Your Epic client ID.|
    |Client Secret|Enter any placeholder value. Epic backend systems apps don't use a client secret because the signed JWT identifies your instance. The field is required, so it needs a value.|
    |Default Grant type|Select **Client Credentials**.|
    |Token URL|Your Epic OAuth token URL.|
    |Send Credentials|Select **As Private Key JWT**. This setting is required. With any other value, Epic rejects the token request.|
    |JWT Provider|Select the JWT provider that you created.|

    \[Omitted image "app-registry.png"\] Alt text: Application registry form, with Default Grant type set to Client Credentials, Send Credentials set to As Private Key JWT, and the JWT Provider selected

5.  Right-click the form header and select **Save**, so that the record stays open.

6.  In the **OAuth Entity Profiles** related list, open the default profile and check that **Grant type** is **Client Credentials** and **Is default** is selected.

    **Note:** Don't add OAuth entity scopes. Epic grants scopes from the app registration, not from the token request.


### Create an OAuth 2.0 credential for Epic

Create an OAuth 2.0 credential that uses the Epic OAuth entity profile, so that the HTTP connection can get access tokens from Epic.

#### Before you begin

Role required: admin

Register Epic as an OAuth provider. See [Register Epic as an OAuth provider](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/fhir-spoke-activate.md).

#### Procedure

1.  Navigate to **All** &gt; **Connections &amp; Credentials** &gt; **Credentials**.

2.  Select **New**, and then select **OAuth 2.0 Credentials**.

3.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Name of the credential. For example, `Epic FHIR backend systems credential`.|
    |Active|Select the check box.|
    |Applies to|If your instance connects to Epic directly, leave the default, **All MID servers**. If you route FHIR requests through a MID Server, for example because your Epic environment is behind a firewall, select **Specific MID servers** and select only the MID Servers that can reach Epic.|
    |OAuth Entity Profile|Select the default profile of the Epic application registry.|

4.  Select **Submit**.

5.  Open the credential and select **Get OAuth Token** to confirm that your instance can get an access token from Epic.

    If the request fails with an `invalid_client` error, see the checks in [Verify the connection to Epic](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/fhir-spoke-activate.md).


### Create the HTTP connection to Epic

Add an HTTP connection to the HL7 FHIR connection and credential alias, so that the spoke actions send requests to your Epic FHIR R4 endpoint with the Epic credential.

#### Before you begin

Role required: admin

You need the following:

-   The OAuth 2.0 credential. See [Create an OAuth 2.0 credential for Epic](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/fhir-spoke-activate.md).
-   The Epic FHIR R4 base URL.

#### About this task

The spoke actions use the `sn_hl7_fhir_spoke.HL7_FHIR` alias rather than a specific connection. The alias can have only one active connection at a time.

#### Procedure

1.  Navigate to **All** &gt; **Connections &amp; Credentials** &gt; **Connection &amp; Credential Aliases**.

2.  Open the alias with the ID `sn_hl7_fhir_spoke.HL7_FHIR`.

3.  In the **Connections** related list, select **New**.

    **Note:** Don't use the **Add Connection** guided setup on the alias for Epic. The guided setup creates a credential that uses the authorization code grant, which Epic backend systems apps don't support.

4.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Name of the connection. For example, `Epic FHIR connection`.|
    |Credential|Select the OAuth 2.0 credential that you created.|
    |Connection alias|`sn_hl7_fhir_spoke.HL7_FHIR`. This value is filled in for you.|
    |Connection URL|Your Epic FHIR base URL without the FHIR version at the end. For example, `https://fhir.epic.com/interconnect-fhir-oauth/api/FHIR`.|
    |Active|Select the check box.|
    |Use MID server|Clear the check box, unless your instance can reach your Epic environment only through a MID Server. In that case, select the check box and choose the MID Server in the **Advanced MID Server Configuration** section.|

5.  In the **Attributes** section, set **API Version** to `R4`.

    The spoke actions build each request URL as `<Connection URL>/<API Version>/<Resource>/<ID>`. For Epic, the result must be your FHIR R4 base URL followed by the resource, for example, `https://fhir.epic.com/interconnect-fhir-oauth/api/FHIR/R4/Location/<ID>`.

    **Important:** Together, the **Connection URL** and **API Version** must form your Epic FHIR R4 base URL. Don't use `baseR4`, which is the default for other FHIR servers. If the URL is incomplete, Epic returns a sign-in page instead of FHIR data, and the actions fail with an `Unexpected token <` error.

    \[Omitted image "connection-full.png"\] Alt text: HTTP connection form with the Connection URL set to the Epic FHIR base URL and, in the Attributes section, API Version set to R4

6.  Select **Submit**.

    **Note:** If the alias already has an active connection, for example to a test environment, deactivate that connection instead of deleting it.


#### Result

The spoke actions now send requests to your Epic FHIR R4 endpoint with an access token from Epic.

### Verify the connection to Epic

Test the spoke actions against your Epic environment and check the outbound requests to confirm that the connection works.

#### Before you begin

Role required: admin

Create the HTTP connection to Epic. See [Create the HTTP connection to Epic](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/fhir-spoke-activate.md).

#### Procedure

1.  In Workflow Studio, select the **Data Streams** tab, open the **Look up Locations Stream** action, and select **Test**.

2.  In the **Name** field, enter a name or a single letter, for example `a`, and select **Run Test**.

    Epic requires at least one search parameter. The test returns the locations whose names start with the value that you entered. Make a note of one of the location IDs.

    **Note:** If the action reports that the inputs are incorrect, add at least one search parameter. If the action completes but the outputs are empty, no records matched your search. Try a broader search.

3.  Open the **Look up Location by ID** action and test it with the location ID from the previous step in the **Location ID** input.

    The test returns the Location data, such as name, status, type, and address.

    **Note:** If the action returns a message that no Location was found with the ID, use an ID from your own Epic environment. IDs from Epic's public sandbox don't exist in other Epic environments.

4.  Navigate to **All** &gt; **System Logs** &gt; **Outbound HTTP Requests** and filter the list for URLs that contain your Epic host name.

    The list shows these requests:

    -   A POST request to your Epic token URL that returns status 200 with an access token.
    -   A GET request to your Epic FHIR R4 endpoint, for example `.../interconnect-fhir-oauth/api/FHIR/R4/Location/<ID>`, that returns status 200 with FHIR JSON.
    **Note:** If a request returns HTML instead of JSON, check the request URL. If the URL doesn't contain your full FHIR R4 path, correct the **Connection URL** or the **API Version** attribute on the HTTP connection. If the URL is correct, check that the OAuth 2.0 credential is selected on the HTTP connection.

    **Note:** If the token request fails with an `invalid_client` error, Epic couldn't verify your JWT. Check the following:

    -   Epic can reach your JWKS URL from the public internet.
    -   The `kid` value in your JWKS endpoint matches the **Key Id** on your JWT signing key.
    -   The `aud`, `iss`, and `sub` claims on the JWT provider match your Epic token URL and client ID.
    -   The **Expiry Interval \(sec\)** on the JWT provider is `300` seconds or less.

#### Result

The HL7 FHIR Spoke actions return data from your Epic environment. You can use them in flows, or use the  to import the data.

#### What to do next

To review outbound requests, flow runs, and access tokens in more detail, see these tables: `sys_outbound_http_log`, `sys_flow_context`, and `oauth_credential`.

