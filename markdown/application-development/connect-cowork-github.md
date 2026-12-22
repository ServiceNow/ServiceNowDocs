---
title: Connect ServiceNow Arc to GitHub
description: Connect ServiceNow Arc to GitHub or GitHub Enterprise so that Arc can review pull requests, check continuous integration \(CI\) results, read code, and manage issues.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/connect-cowork-github.html
release: brazil
topic_type: task
last_updated: "2026-09-27"
reading_time_minutes: 1
keywords: [GitHub connector, GitHub Enterprise, personal access token, pull requests]
breadcrumb: [Connectors in Arc, Use, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Connect ServiceNow Arc to GitHub

Connect ServiceNow Arc to GitHub or GitHub Enterprise so that Arc can review pull requests, check continuous integration \(CI\) results, read code, and manage issues.

## Before you begin

Role required: sn\_app\_arc.user

## Procedure

1.  From your user name, navigate to **Settings** &gt; **Connectors**.

2.  Select **Add**.

3.  From the **Connector type** list, select **GitHub**.

4.  In the **Hostname** field, enter your GitHub host, such as github.com or your GitHub Enterprise hostname.

5.  In the **Token** field, paste your personal access token.

    To get a personal access token from GitHub:

    1.  Go to [https://code.devsnc.com/](https://code.devsnc.com/)

    2.  Select the user icon.

    3.  Navigate to **Settings** &gt; **Developer Settings** &gt; **Personal access tokens**.

    4.  Under **Select scopes**, select the **repo** check box, and under **admin:org**, select the **read:org** check box.

    5.  Copy the token starting with `ghp_` or `gho_`.

6.  To see how to get a token with the GitHub CLI, select **Show setup instructions**.

7.  In the **Label** field, enter a name for the connection.

8.  Select **Add Host**.

    The host is added, and the token is saved.


**Parent Topic:**[Connectors in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/connectors-in-cowork.md)

