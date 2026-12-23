---
title: Connect ServiceNow AI Experience Lab for VS Code extension to an instance
description: Connect the ServiceNow AI Experience Lab for VS Code extension to your ServiceNow instance to access instance files, deploy changes, and preview your work.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/application-development/connect-servicenow-ai-experience-lab-for-vs-code-to-instance.html
release: zurich
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 2
keywords: [ServiceNow AI Experience Lab for VS Code, VS Code, instance connection, authentication]
breadcrumb: [Configure, ServiceNow AI Experience Lab for VS Code extension, Building pro-code applications, Developing your application, Building applications]
---

# Connect ServiceNow AI Experience Lab for VS Code extension to an instance

Connect the ServiceNow® AI Experience Lab for VS Code extension to your ServiceNow instance to access instance files, deploy changes, and preview your work.

## Before you begin

Role required: none

The ServiceNow® AI Experience Lab for VS Code extension requires the following:

<table id="table_imf_rfb_dkc"><thead><tr><th>

Application

</th><th>

Version

</th><th>

Resources for more information

</th></tr></thead><tbody><tr><td>

Visual Studio Code

</td><td>

1.97 or later

</td><td>

[Visual Studio Code updates](https://code.visualstudio.com/updates/v1_132)

</td></tr><tr><td>

Node.js

</td><td>

24 or later

</td><td>

[Node.js](https://nodejs.org/en/download)

</td></tr><tr><td>

pnpm

</td><td>

10 or later

</td><td>

[pnpm](https://pnpm.io/installation)

</td></tr><tr><td>

ServiceNow SDK

</td><td>

4.14 or later

</td><td>

[ServiceNow SDK](https://www.npmjs.com/package/@servicenow/sdk)

</td></tr><tr><td>

ServiceNow instance

</td><td>

-   Australia Patch 5 or later
-   Zurich Patch 12 or later

</td><td>

Prepare your upgrade

</td></tr></tbody>
</table>## Procedure

1.  Add a new instance.

    -   From the home screen, select **Connect to an instance**.
    -   From the command palette, select **Lux: Add ServiceNow Instance**.
2.  In the authentication type field, select either **Basic** or **OAuth** to match your instance configuration.

3.  In the instance URL field, enter the URL for your instance, including the protocol.

    For example, `https://<instance-name>.service-now.com`.

4.  Enter your instance username and password.

    For OAuth authentication, complete the additional authentication steps in the browser window that opens.

5.  In the instance alias field, enter a name for your instance.

6.  If your account has multifactor authentication \(MFA\) enabled, enter the 6-digit code from your authenticator app when prompted.

    The extension masks the code as you type it. The extension supports only authenticator app \(TOTP\) codes. Other MFA methods, such as push notifications, SMS, or email, aren't supported.

    -   If you enter a wrong code, the prompt shows the reason and the number of attempts you have left. You have 3 attempts.
    -   If you use all of your attempts, or you don't enter a code within 5 minutes, the connection fails. You can then start again.
    -   If you cancel the prompt, the extension doesn't save the instance.

## Result

If your instance is connected successfully, a notification in Visual Studio Code indicates that your instance has been added and lists the instance name.

After you connect with an MFA account, the extension uses the same login when you browse the instance, run scripts, preview, and deploy, so it doesn't ask for a code for each feature. If your login expires, the extension asks for a new code once and then continues where you left off.

If you reload VS Code, the extension doesn't ask for a new code for up to 12 hours after you last entered one. After that, the extension asks for a new code.

Background updates, such as refreshing the project's `.env` file, never open a code prompt. If you aren't logged in with an MFA account, the `.env` file contains only the instance URL until you deploy, run a script, or log in.

