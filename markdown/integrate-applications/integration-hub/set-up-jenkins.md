---
title: Set up the Jenkins spoke
description: Integrate the ServiceNow instance and Jenkins using basic authentication to authenticate ServiceNow requests.Add and configure a Jenkins v2 connection to authenticate ServiceNow requests in Jenkins v2 spoke.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/integration-hub/set-up-jenkins.html
release: brazil
product: Integration Hub
classification: integration-hub
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Jenkins v2 Spoke, Integration Hub spokes, Build integrations, Integration Hub, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Set up the Jenkins spoke

Integrate the ServiceNow instance and Jenkins using basic authentication to authenticate ServiceNow requests.

## Before you begin

-   Request an Integration Hub subscription.
-   Activate the Jenkins spoke.
-   Role required: admin.

## Configure a connection for the Jenkins v2 spoke

Add and configure a Jenkins v2 connection to authenticate ServiceNow requests in Jenkins v2 spoke.

### Before you begin

Role required: admin.

### Procedure

1.  Navigate to **All** &gt; **Process Automation** &gt; **Workflow Studio**.

2.  Click the **Integrations** tab.

3.  Under **Connections**, toggle and enable the **Outbound** connections.

4.  Locate the alias for **Jenkins\_v2** and click **View Details**.

    -   To configure the default connection and credential alias record that is shipped along with the Jenkins v2 spoke, click **View Details**.

        \[Omitted image "jenkins-v2-conn-template.png"\] Alt text: Connection template for Jenkins V2

    -   To manage more than one Jenkins v2 spoke connection records, you should create a new child alias record by clicking **Add Connection**. For more information about using multiple connections, see [Supporting multiple connections](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/support-multiple-connections.md).
    If you are configuring the spoke for the first time, click **Configure**. Otherwise, click **Edit**.

    \[Omitted image "jenkins-v2-conn-config.png"\] Alt text: Jenkins v2 connection configuration

5.  On the form, fill in these fields:

    |Field|Description|
    |-----|-----------|
    |Connection Information|
    |Connection Name|Name to uniquely identify the connection. For example, `Jenkins v2 connection`.|
    |Connection URL|Base URL to connect to Jenkins. The format of URL should be: https://&lt;host\_ip\_address&gt;:&lt;port&gt;. For example, `https://198.51.100.24:8080`.|
    |Credential Information|
    |User Name|User name of your Jenkins account.|
    |Password|API token of your Jenkins account.|

    \[Omitted image "jenkinsv2-conf-template.png"\] Alt text: Configure connection for the Jenkins v2 spoke.

6.  Click **Save**.

7.  Navigate to **All** &gt; **Connections &amp; Credentials** &gt; **Connections**.

8.  Open the newly created connection record for Jenkins v2 spoke.

9.  From the **Advanced MID Server Configuration** tab, specify the MID Server settings.


### Result

The spoke connection is configured and ready to be used.

