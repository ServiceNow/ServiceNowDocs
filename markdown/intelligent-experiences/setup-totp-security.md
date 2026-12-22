---
title: Set up TOTP authorization for sensitive actions
description: Require a time based one time password \(TOTP\) code before you approve a sensitive action, such as changing records, deleting files, or sending messages for you.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/setup-totp-security.html
release: australia
topic_type: task
last_updated: "2026-09-27"
reading_time_minutes: 1
keywords: [TOTP, authenticator app, security, action approvals]
breadcrumb: [Approvals in Arc, Use, ServiceNow Arc, Enable AI experiences]
---

# Set up TOTP authorization for sensitive actions

Require a time based one time password \(TOTP\) code before you approve a sensitive action, such as changing records, deleting files, or sending messages for you.

## Before you begin

An authenticator app must be installed and set up on your mobile device.

Role required: sn\_app\_arc.user

## Procedure

1.  Navigate to **Settings** &gt; **Security**.

2.  Under **TOTP Authorization**, select **Set Up TOTP**.

    A QR code and a secret code appear.

3.  Add Arc to your authenticator app.

    -   To use the QR code, scan it with your authenticator app.
    -   To enter the secret code manually, copy the value in the **Secret** field and enter it in your authenticator app.
4.  In the **Verify** field, enter the six-digit code from your authenticator app.

5.  Select **Verify**.

6.  Select the **Require TOTP for action approvals** check box.


## Result

Before you approve a sensitive action, Arc prompts you for a code from your authenticator app.

**Parent Topic:**[Approvals in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/approvals-arc.md)

