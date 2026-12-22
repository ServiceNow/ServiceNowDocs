---
title: Troubleshoot Arc
description: Resolve common Arc issues, such as a token page that keeps appearing, sign in errors, AI connection errors, and sandbox failures.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/troubleshoot-arc.html
release: brazil
topic_type: reference
last_updated: "2026-10-28"
reading_time_minutes: 11
keywords: [troubleshooting, token page, Keychain, GAIC errors, AI connection errors, sandbox errors, sign in errors]
breadcrumb: [Reference, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Troubleshoot Arc

Resolve common Arc issues, such as a token page that keeps appearing, sign in errors, AI connection errors, and sandbox failures.

## Arc keeps showing the token page

If Arc keeps showing the token page instead of opening, try these fixes in order on a macOS.

1.  Quit every open copy of Arc by pressing **Command+Q**, and then open the latest version.
2.  If the token page still appears, quit Arc again. In Activity Monitor, search for `arc-server`, quit any process that's still running, and then open Arc.
3.  If the token page still appears, get your token from Keychain by running this command in Terminal, and then paste the token into the token page.

    ```bash
    security find-generic-password -s "ServiceNow Arc" -a "servicenow-arc-credentials" -w | python3 -c 'import json,sys; print(json.load(sys.stdin)["server-token"])'
    ```


**Important:** This command shows your Arc credentials in Terminal. Run it only on your own computer, and don't share the output.

## Sign in errors

If Arc shows an error when you sign in, check these two causes:

-   Your account on the instance doesn't have the sn\_app\_arc.user role. Ask your administrator to grant it.
-   The ServiceNow Arc plugin isn't installed on the instance you're connecting to. Ask your administrator to install it, and then sign in again.

If you reopen Arc and your instance is unavailable, then select **Continue** to try again, or select **← Back** to sign in to a different instance. The new instance replaces the previous one.

## AI connection errors

When Arc can't get a response from the AI service on your instance, it shows a message that explains what went wrong.

|Message|Code|Likely cause|What to do|
|-------|----|------------|----------|
|`No ServiceNow instance connected`|GAIC\_NOT\_CONNECTED|No instance is set up in Arc.|Connect an instance in settings.|
|`Can't reach your ServiceNow instance`|GAIC\_UNREACHABLE|A network, VPN, proxy, or firewall is blocking the connection, or DNS failed.|Check your VPN and proxy, confirm that the instance URL loads in a browser, and then retry.|
|`Your ServiceNow sign-in expired`|GAIC\_AUTH\_EXPIRED|The OAuth refresh token expired or was revoked \(HTTP 401, invalid\_grant\).|Select **Reconnect** and sign in again. Your chat is saved. If this keeps happening, your administrator checks the OAuth application and its token lifespan.|
|`Arc AI isn't set up on this instance`|GAIC\_ENDPOINT\_MISSING|The Arc app isn't installed, active, or upgraded, so its REST endpoint returns HTTP 404.|Your administrator installs, activates, or upgrades sn\_app\_cowork and checks that its REST API path exists.|
|`Your instance's AI connection isn't set up correctly`|GAIC\_CONFIG\_INVALID|Capability validation failed, for example because the connection has no sys\_alias hierarchy, or the backend returned code 100002 to 100005, 200000, or 300002.|Share the error code with your administrator, who checks the model records and their connection aliases in sys\_generative\_ai\_config.|
|`Arc AI is busy`|GAIC\_RATE\_LIMITED|You reached the request limit or quota \(HTTP 429\).|Wait a minute, and then retry. If this happens often, your administrator reviews the rate limits and quota.|
|`The response stopped partway`|GAIC\_TIMEOUT|The model or instance responded slowly, or the response stream stalled.While it waits, Arc shows `This is taking longer than expected, still working on it`.|Retry. If it keeps happening, shorten your request and ask your administrator to check instance performance.|
|`Your instance is asleep`|GAIC\_INSTANCE\_ASLEEP|A developer or demo instance is hibernating, or the instance returned a web page instead of a response.|Open the instance in a browser, wait about 2 minutes, and then retry.|
|`You don't have access to this AI capability`or `Arc can't run right now. Contact your admin to verify if the Arc skill is enabled in the AI Admin Center.`|GAIC\_ACCESS\_DENIED|The ServiceNow Arc skill is turned off in the AI Admin Center, oryour user or role isn't entitled to the AI capability \(HTTP 403, skill\_access\_denied\).|Your administrator turns on the ServiceNow Arc skill in the AI Admin Center, orgrants the required role or entitlement, and then you retry.|
|`Your request was blocked by a safety check`|GAIC\_CONTENT\_BLOCKED|A guardrail or moderation check blocked the request \(code 300000, 300100, 300200, or 300300\).|Rephrase your request. Sending the same text again hits the same block.|
|`Invalid input`|GAIC\_INVALID\_INPUT|The message was empty or malformed \(INVALID\_REQUEST or code 100001\).|Type a message with more detail and send it again.|
|`Something went wrong`|GAIC\_UNKNOWN|An error that doesn't match another type, such as HTTP 502 from the AI service, a privacy check failure \(code 100006\), or code 100010, 200001, 300001, 300400, 400001, or 400002.|Retry once. If it keeps happening, copy the diagnostics and give the log ID to your administrator.|

## Sandbox errors on a macOS

To investigate, check `~/.servicenow-cowork/arc-server.log` and the openshell-gateway log.

**Note:** Sandbox provisioning requires at least 10 GB of free disk space.

|Symptom|What to do|
|-------|----------|
|The sandbox shows as ready, but every command fails, or you see `Policy fetch failed ... transport error`.|Quit Arc, delete `~/.servicenow-cowork/openshell-vm-state`, and then restart Arc.|
|You see `CreateSandbox ... Connection refused`, or `Sandbox entered error state` repeats after a network or VPN change.|In Activity Monitor, search for `openshell-gateway` and quit it. Wait for Arc to recreate the sandbox.|
|`draft_policy_chunk` is stuck for more than 30 seconds.|Quit Arc, delete `~/.servicenow-cowork/openshell-vm-state/gateway.db`, and then restart Arc.|
|You see `compute-driver.sock` refused.|Quit Arc, delete `~/.servicenow-cowork/openshell-vm-state/gateway.db`, and then restart Arc.|
|You see `VM exited with status 1` with no console output.|Contact your administrator.|
|You see `tar extraction failed`, `Checksum mismatch`, or `download failed`.|Your administrator confirms that the `sn_app_cowork.cowork_plugins_manifest` system property has a `Sandbox Image` node with all its values, and that the property value is valid JSON. Also confirm that install.service-now.com isn't blocked on your computer.|

## Sandbox errors on Windows

To investigate, check `%USERPROFILE%\.servicenow-cowork\arc-server.log` and the sandbox logs in `%USERPROFILE%\.microsandbox\sandboxes\arc-sandbox-<guid>\logs`.

**Note:** Sandbox provisioning requires at least 10 GB of free disk space.

Use the following fix if you see any of these symptoms:

-   The sandbox shows as ready, but commands fail, for example with `spawn "/bin/sh": No such file or directory` in kernel.log.
-   Sandbox setup fails repeatedly with the same error.
-   A corrupted root file system or a checksum error appears the first time the sandbox is created. In this case, your administrator also confirms that the `sn_app_cowork.cowork_plugins_manifest` system property has an `Arc Windows Sandbox image` node with valid JSON, and that install.service-now.com isn't blocked on your computer.

To fix these issues:

1.  Quit Arc.
2.  Delete `%USERPROFILE%\.servicenow-cowork\microsandbox-vm-state`.
3.  Delete the `%USERPROFILE%\.microsandbox` folder.
4.  Restart Arc.

Arc runs every agent command inside an isolated sandbox, a lightweight virtual machine that uses the Windows Hypervisor Platform. If the sandbox doesn't start, check that CPU virtualization is turned on in the computer's BIOS and that the Windows Hypervisor Platform feature is turned on.

**Important:** Don't turn on the full Hyper-V role. Arc needs only the Windows Hypervisor Platform.

To check virtualization and the Windows Hypervisor Platform:

1.  Open Windows PowerShell as an administrator. Select **Start**, enter `PowerShell`, right-click **Windows PowerShell**, and select **Run as administrator**.
2.  Run these commands to check BIOS virtualization and the Windows Hypervisor Platform feature.

    ```powershell
    Get-ComputerInfo -Property "HyperVRequirementVirtualizationFirmwareEnabled","HyperVisorPresent"
    Get-WindowsOptionalFeature -Online -FeatureName HypervisorPlatform | Select FeatureName, State
    ```

    The output shows whether firmware virtualization is turned on and the state of the Windows Hypervisor Platform feature, for example:

    ```
    HyperVRequirementVirtualizationFirmwareEnabled : True
    HyperVisorPresent                              : True
    
    FeatureName        State
    -----------        -----
    HypervisorPlatform Enabled
    ```

3.  If HyperVRequirementVirtualizationFirmwareEnabled is False, turn on virtualization in the BIOS. These steps apply to most Intel based Lenovo ThinkPad computers. Other manufacturers follow a similar pattern, but the keys and menu names differ.
    1.  Restart the computer, and while it starts, press **F1** repeatedly to open BIOS Setup. On some Lenovo models, press **Enter** at the Lenovo screen first, and then press **F1**.
    2.  Navigate to **Security** &gt; **Virtualization**.
    3.  Set **Intel \(VMX\) Virtualization Technology** to **Enabled**, and if it's listed, set **Intel VT-d Feature** to **Enabled**.
    4.  Press **F10** and select **Save and Exit**. The computer restarts.
    5.  Run the check commands again, and confirm that HyperVRequirementVirtualizationFirmwareEnabled is True.
4.  If HypervisorPlatform is Disabled, turn on the Windows Hypervisor Platform feature.

    1.  Select **Start**, enter `Turn Windows features on or off`, and open it.
    2.  Select the **Windows Hypervisor Platform** check box.
    3.  Select **OK**, and wait for Windows to apply the change.
    4.  When prompted, select **Restart now**.
    You can also turn on the feature by running this command in PowerShell as an administrator, and then restarting the computer when prompted:

    ```powershell
    Enable-WindowsOptionalFeature -Online -FeatureName HypervisorPlatform -All
    ```

    After the computer restarts, run the check commands again, and confirm that HyperVRequirementVirtualizationFirmwareEnabled is True and HypervisorPlatform is Enabled.


## The update screen asks for an administrator password

If Arc is installed for all users of a Mac, or installed for all users on a Windows computer, updating from Arc requires administrator rights. If you can't enter an administrator password, Arc stays on the update screen.

To fix this issue, ask your administrator to deliver the new version through your organization's mobile device management \(MDM\) tool. To stop the prompt on managed computers, your administrator can turn off automatic updates. For more information, see [Deploying Arc to managed computers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/deploy-arc-mdm.md).

## ServiceNow instance errors

|Symptom|What to do|
|-------|----------|
|A chat shows `This chat's ServiceNow instance is disconnected, so the chat is read-only. Reconnect the instance, or start a new chat on another one.`|Reconnect the instance, or start a new chat on a connected instance. For more information, see [Manage your ServiceNow instances in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/manage-servicenow-instances-arc.md).|
|You can't sign in to a secondary instance.|Confirm that you have an account on that instance and that the Arc app is installed on it. If it isn't, contact that instance's administrator.|
|A scheduled run doesn't start or fails.|Check the reason shown in the schedule's chat or on its card in **Schedules**, such as the sandbox not being ready, the Arc desktop app not being open for a schedule that needs the browser, or the schedule's instance not being connected. Arc doesn't move a schedule to another instance. Reconnect the instance, or edit the schedule to select a connected one.|

## Web Automation issues

|Symptom|What to do|
|-------|----------|
|Arc says `Browser automation is turned off by your administrator's policy.`|Your organization turned off Web Automation for your account. Ask your administrator.|
|The browser shows `This site is blocked for Arc`.|Your organization's network rules block the site. Select **Copy details**, and send them to your administrator to ask for access.|
|Arc can read a site but can't click, type, or submit on it.|Your organization allows only reading on sites that no rule names. Ask your administrator to allow the site.|
|Arc can't open the browser because other chats already have one open.|In this release, up to six chats can have a browser open at a time. Close the browser in a chat you're done with, and try again.|
|Arc can't open another tab.|A chat can have four tabs open. Close a tab, or start a new chat.|
|Arc is waiting and nothing happens.|It handed the browser to you. Complete the sign in or check in the browser, and then select **Continue** or reply in the chat.|
|Arc says the browser it used earlier is closed.|The browser closes 10 minutes after a task ends, 60 minutes after a handoff you don't complete, or when you restart Arc, and its sign ins go with it. Ask again, and sign in again if the site asks.|
|Arc types in a field, but nothing appears.|Some custom input fields ignore the way Arc enters text. Select **Take control**, and do that step yourself.|
|Arc selects a link, but nothing happens.|In this release, links that are set to open in a new tab don't work when Arc selects them. Links that open in the same tab work as usual.|
|Arc can't upload a file to a site.|Arc can't choose files. Select **Take control**, and upload the file yourself with the site's upload button.|
|The browser doesn't open an address on your computer or your private network, such as an intranet site.|Web Automation refuses these addresses, whatever your organization's network rules say. Open the site in your own browser instead.|
|Arc says your organization's network policy is still loading, or is out of date.|If it's loading, wait a few seconds, and try again. If it's out of date, check that your primary instance is connected and that you're signed in. If it stays out of date, ask your administrator.|
|A scheduled run shows `(waiting for you)`.|A page needs a sign in or a check. Open the run's chat, complete the step in the browser, and then select **Continue**.|
|A scheduled run that uses the browser doesn't start.|Check the reason on the schedule's card in **Schedules**. Keep the Arc desktop app open when the schedule is due, or ask your administrator if browser automation is turned off. To let the schedule run without the browser, edit it and turn on **Run without the in-app browser**.|

## Skills published by your organization

|Symptom|What to do|
|-------|----------|
|A skill your administrator published doesn't appear on the **Discover** or **Installed** tab.|Arc gets new skills when it syncs your policy. Check when that last happened under **Settings** &gt; **Agent Sandbox**, in **Last Policy Sync**. If it synced after the skill was published, ask your administrator to check that the skill's version is published and that its link on your policy is active.|
|Installing a skill shows `This skill isn't available to you right now.` or `Sign in to ServiceNow to install this skill`.|For the first message, Arc refreshes your policy on its own. Wait a minute, and try again. For the second, sign in to your primary ServiceNow instance, and try again.|

**Parent Topic:**[ServiceNow Arc reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/servicenow-cowork-reference.md)

