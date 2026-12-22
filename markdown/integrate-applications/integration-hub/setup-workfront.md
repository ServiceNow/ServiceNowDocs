---
title: Set up the Workfront spoke
description: Set up an outbound integration between the ServiceNow instance and the Workfront instance.Generate an API key for authenticating Workfront API requests.Create a connection record between the ServiceNow instance and the Workfront instance. The connection record consists of the connection details and the API key.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/integration-hub/setup-workfront.html
release: brazil
product: Integration Hub
classification: integration-hub
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Workfront Spoke, Integration Hub spokes, Build integrations, Integration Hub, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
solution_area: Data and Analytics
solution_area_id: SOLU028
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Set up the Workfront spoke

Set up an outbound integration between the ServiceNow instance and the Workfront instance.

## Before you begin

-   Request an Integration Hub subscription.
-   Activate the Workfront spoke.
-   Workfront role required: Administrator
-   Role required: admin

## Generate a Workfront API key

Generate an API key for authenticating Workfront API requests.

### Before you begin

Role required: Workfront administrator

### Procedure

1.  From a web browser, open [Adobe Workfront](https://www.workfront.com).

2.  Log in to the [Adobe Workfront](https://www.workfront.com) instance.

3.  On the page header of your Adobe Workfront instance, select the main Menu icon \(\[Omitted image "main-menu-icon.png"\] Alt text: Main Menu icon.\).\[Omitted image "adobe-workfront-main-menu.png"\] Alt text: Main menu on homepage.

4.  Select the Setup icon \(\[Omitted image "adobe-workfront-setup.png"\] Alt text: Setup icon.\).

5.  From the left navigation menu of the Setup page, navigate to **System** &gt; **Customer Info**.

6.  In the API Key Settings section, select **Generate API Key**.\[Omitted image "adobe-workfront-generate-API.png"\] Alt text: Generate API Key link.

    The API key is generated.

7.  Copy the API key and save for later use.

8.  To set an expiry date to the API key, in the **After creation, API keys expire in** list, select the time period.

9.  Click **Save**.


## Create a Workfront connection record

Create a connection record between the ServiceNow instance and the Workfront instance. The connection record consists of the connection details and the API key.

### Before you begin

Role required: admin

### Procedure

1.  Log in to the ServiceNow instance.

2.  Navigate to **Process Automation** &gt; **Flow Designer**.

3.  Select **Connections**.

4.  In the Search all connections field, enter `workfront`.

5.  On the Workfront tile, click **View Details**.\[Omitted image "workfront-spoke-view-details.png"\] Alt text: View Details button.

6.  Click **Configure**.\[Omitted image "workfront-spoke-configure-button.png"\] Alt text: Configure button.

7.  Fill the form.

<table id="table_xd2_qht_lnb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Connection Name

</td><td>

Name of the Workfront connection. **Note:** The default name of the first connection record is Workfront and it's read-only. To provide a custom name, you must create another connection record.

</td></tr><tr><td>

Connection URL

</td><td>

URL for the connection. Enter `https://<*domain-name*>.my.workfront.com`, where &lt;*domain-name*&gt; is your company subdomain.

</td></tr><tr><td>

API Key

</td><td>

The API key that you generated from the Workfront instance. To learn how to generate an API key, see [Generate a Workfront API key](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/setup-workfront.md).

</td></tr></tbody>
</table>8.  Click **Configure Connection**.


