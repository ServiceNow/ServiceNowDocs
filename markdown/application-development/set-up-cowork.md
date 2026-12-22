---
title: Set up ServiceNow Arc
description: Connect Arc to your ServiceNow instance, pick a first task, and tell Arc about your role, so it can tailor its help from the start.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/set-up-cowork.html
release: brazil
topic_type: task
last_updated: "2026-09-24"
reading_time_minutes: 3
keywords: [set up Arc, onboarding, first task, primary instance, secure sandbox]
breadcrumb: [Configure, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Set up ServiceNow Arc

Connect Arc to your ServiceNow instance, pick a first task, and tell Arc about your role, so it can tailor its help from the start.

## Before you begin

Role required: sn\_app\_arc.admin or sn\_app\_arc.user

## About this task

-   After you sign in, Arc sets up its secure sandbox in the background while it introduces itself and offers to help you complete your first task
-   If you use an older Arc build, or your organization turned off conversational onboarding, you see the classic setup screens instead, which ask for your workspace folder and show the sandbox setup as separate steps.

## Procedure

1.  Open the ServiceNow Arc application.

2.  When macOS asks for access to your keychain, enter your login keychain password, and then select **Always Allow**.

    Your login keychain password is usually the password you use to log in to macOS.

    To grant access for this session only, select **Allow** instead.

3.  On the first screen, enter your instance name in the **Instance URL** field.

    This instance is set to your primary instance. Its policy governs how Arc runs. After setup, you can add secondary instances. For more information, see [Primary and secondary instances in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/multiple-servicenow-instances-arc.md).

4.  Select a login method.

    -   **Sign in within ServiceNow Arc**: Use your password or PIN.
    -   **Sign in via browser**: Use any login method that your instance supports, such as single sign on \(SSO\).
5.  Select **Sign in with ServiceNow**.

6.  Enter your user name and password, and then select **Log in**.

7.  If the **Update Required** dialog box appears, select **Update &amp; Restart**.

    After Arc restarts, log in again.

8.  Select **Continue**.

    If you reopen Arc and your instance is unavailable, select **Continue** to try again, or select **Back** to sign in to a different instance. The new instance replaces the previous one.

9.  When Arc asks what to start with, select a first task, or select **Not right now**.

    -   **Find me an interesting read**
    -   **Set up a daily briefing**: Arc creates a weekday schedule that you can edit, and runs it once right away.
    -   **Take over a routine task from me**: Arc helps you find a routine task that it can do for you.
    The daily briefing and the routine task need Microsoft 365. If you pick one of them, select **Connect Microsoft 365** when Arc asks.

    While you chat, a panel beside the conversation shows the progress of **Setting up your secure sandbox**. If you pick a different task after one has started, Arc stops the first one and removes what it created, such as the briefing's schedule.

10. If Arc asks, select your role and your communication style.

    For communication style, choose **Concise**, **Balanced**, or **Walk me through it**. Arc saves your answers. To change them later, go to **Settings** &gt; **Personalization**.

11. On the last screen, check your workspace folder, and then select **Start Using Arc**.

    The screen shows your model, user, workspace, and focus, which is your role. To use a different workspace folder, select **Change**, or **Set folder** if none is set.


## Result

Arc opens and is ready to use.If you picked a first task, Arc starts it as soon as the sandbox is ready. You can change your workspace and other options at any time in **Settings**.

For more information about resolving common issues, see [Troubleshoot Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/troubleshoot-arc.md).

**Parent Topic:**[Configuring ServiceNow Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/servicenow-cowork-configuring.md)

