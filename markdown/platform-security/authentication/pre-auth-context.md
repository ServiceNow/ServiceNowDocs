---
title: Pre authentication context
description: The pre authentication policy context defines how and when a policy is enforced during the login process. The policy used in this context executes before your users see a login screen.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/platform-security/authentication/pre-auth-context.html
release: australia
product: Authentication
classification: authentication
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 3
breadcrumb: [Authentication policy contexts, Adaptive authentication, Authentication, Access Management]
---

# Pre authentication context

The pre authentication policy context defines how and when a policy is enforced during the login process. The policy used in this context executes before your users see a login screen.

## Pre authentication context record

Policies in the pre authentication context execute when a user first accesses the instance, before they see a login screen.

You can use the pre authentication context to allow or deny access before your users are prompted for login credentials based on your selected policy. Because these policies evaluate before a user enters any information, those policies can’t take criteria such as a user's roles or groups into account.

Use the fields in the **Pre Authentication policy context** record to define how your instance uses your policy.

<table id="table_otz_ngr_2qb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the policy context. This field is static and can’t be changed.

</td></tr><tr><td>

Description

</td><td>

Description of the context

</td></tr><tr><td>

Default Policy

</td><td>

Defines the default behavior of this context when evaluating the policy. Select from the following options.-   **Allow Policy**

Denies access to all users by default, and only allows access when the conditions the policy selected in the **Allow Policy** field evaluate to true.

-   **Deny Policy**

Allows access to all users by default, and only denies access when the conditions the policy selected in the **Deny Policy** field evaluate to true.


</td></tr><tr><td>

Allow Policy

</td><td>

The policy used for this context uses. This field appears only when the **Default Policy** field is set to **Allow Policy**.

</td></tr><tr><td>

Deny Policy

</td><td>

The policy used for this context uses. This field appears only when the **Default Policy** field is set to **Deny Policy**.

</td></tr></tbody>
</table>**Note:**

Allow Policy denies access to all users by default. Deny Policy allows access to all users by default. After an upgrade to Zurich, check this field. See [Changes due to the Multi-factor Authentication enforcement](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-security/authentication/changes-mfa-enforcement.md).

**Note:**

You can only use the [IP Filter](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-security/authentication/ip-filter.md), [Trusted Mobile App Filter](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-security/authentication/mobile-adaptive-authentication.md), and [Location Filter](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-security/authentication/location-filter.md) criteria in the Pre Authentication Policy Context.

## Policy inputs and conditions

The **Policy Input** and **Policy Conditions** tabs display the inputs and conditions of the policy selected in the **Allow Policy** or **Deny Policy** field. These tabs serve as a reference, but can’t be used to change the policy inputs or conditions. To modify your policy, navigate to the policy using the reference icon \(\[Omitted image "reference-icon.png"\] Alt text: Reference icon\) next to the **Allow Policy** or **Deny Policy** field.

This example shows a pre authentication policy context record configured to deny access by default. The context uses a policy called **Deny access policy**. That policy has a set of inputs and conditions that are displayed in the **Policy Input** and **Policy Condition** tabs.

**Note:**

-   Only the [IP Filter](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-security/authentication/ip-filter.md), [Trusted Mobile App Filter](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-security/authentication/mobile-adaptive-authentication.md), or [Location Filter](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-security/authentication/location-filter.md) criteria can be used in the pre authentication policy context.
-   On the Condition form, the platform displays the message `You can only use the IP Filter, Trusted Mobile App Filter and Location Filter criteria in the Pre Authentication Policy Context.` when you add other criteria to a pre authentication policy condition.
-   If you activate an authentication policy that is attached to the pre authentication context, the platform runs a self-lockout check. The check evaluates the policy against your current IP address and country. If the policy could block your current session, the platform aborts the activation and displays the error message `This Authentication policy is attached to the Pre Authentication Context, Current session may get blocked by Activating this policy. Aborting the operation.` The check doesn't run when Adaptive Authentication is disabled, when the request is a loopback request, or when the selected policy is inactive or has no conditions. In those cases, you can be locked out.

    \[Omitted image "pre-auth-policy-activation-blocked"\] Alt text: Error message shown when activating an authentication policy that is attached to the pre authentication context.


\[Omitted image "pre-auth-context.png"\] Alt text: Pre-authentication policy context record

