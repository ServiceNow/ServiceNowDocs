---
title: SMS One-time passcode \(OTP\) authentication
description: SMS OTP sends a temporary numeric code to the caller's registered mobile number. The caller keys in or reads the code back on the call. It is a medium-assurance factor, recommended only as the second factor in MFA.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/platform-security/authentication/sms-otp-authentication.html
release: australia
product: Authentication
classification: authentication
topic_type: concept
last_updated: "2026-12-14"
reading_time_minutes: 4
keywords: [SMS One-time Passcode, OTP, authentication, ServiceNow, secondary factor, identity verification, medium-risk scenarios, SIM-swapping, interception, delays, mobile network availability]
breadcrumb: [Configure authentication factors for AI voice agents, Authentication factors, Authentication, Access Management]
---

# SMS One-time passcode \(OTP\) authentication

SMS OTP sends a temporary numeric code to the caller's registered mobile number. The caller keys in or reads the code back on the call. It is a medium-assurance factor, recommended only as the second factor in MFA.

## Key facts

|Attribute|Detail|
|---------|------|
|Assurance|Medium|
|Input|Voice or keypad|
|Single factor|Not recommended|
|First factor \(MFA\)|Not recommended|
|Second factor \(MFA\)|Recommended|
|Can serve identification|No|
|Caller app or pre-enrollment|None. The caller needs a phone that can receive SMS.|
|Caller internet connection|Not required. SMS runs over the mobile network.|
|Admin setup complexity|Medium|
|Available since|Yokohama Patch 13 and later|
|Voice input available since|Zurich Patch 7 and later, and Australia Patch 1 and later|
|Code length|6 digits|
|Expiration window|Configurable.|
|Retries|The platform behavior was 3–4 retries at Q4. Making this configurable is not required.|
|Active providers|One provider setup active at a time|

## Risks

-   Vulnerable to SIM-swapping
-   Vulnerable to interception and delivery delays
-   Susceptible to phishing

These risks are why it is not recommended as a single or first factor.

## Prerequisites

-   Now Assist for Platform \(`sn_genai_platform`\) is installed. It is required for AI voice agents. Installing it requires the `sn_aia_admin` role.
-   MFA is enabled on the instance \(`glide.authenticate.multifactor`\). This property defaults to true from Yokohama onwards and is the same instance-level setting that governs MFA generally.
-   The SMS OTP plugin \(`com.snc.authentication.sms_mfa`\) is installed.
-   A provider \(Twilio or custom\) is configured by a user with the `auth_factors_admin` role.
-   SMS OTP is activated in the Authentication Factor \(`sys_authentication_factor`\) table. The SMS OTP record is inactive by default, so set it to true before you configure the factor in Assistant Designer.
-   A Twilio account is created and configured separately, and an Account SID and Auth Token are available.

## Setup: Twilio \(default supported provider\)

1.  Install the plugin `com.snc.authentication.sms_mfa`.
2.  Go to **All** &gt; **Multi-factor Authentication** &gt; **Providers**.
3.  Create or activate a Twilio provider record.
4.  Enter the Twilio Account SID from the Twilio console.
5.  Set **Active** to true.

To send SMS, you must first create and configure a Twilio account separately.

|Step|Action|
|----|------|
|a|Go to **All** &gt; **Notify** &gt; **Administration** &gt; **Twilio Direct Configuration**|
|b|On the Twilio Account Properties page, enter the Account SID|
|c|Enter the Auth Token|
|d|Select **Connect**|

## Setup: custom provider

If you don't want to use Twilio, go to **All** &gt; **Multi-factor Authentication** &gt; **Providers** &gt; **New** and set **Provider** to **Custom**. The record requires:

-   Provider Configuration Table
-   Provider Configuration Record
-   Script
-   User table
-   User field
-   Message Template

The Infobip Provider Configuration is an example you can use as a reference when you set up a non-Twilio provider. For more information, see [Multi-factor authentication Providers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-security/authentication/multi-factor-authentication-providers.md) and [Configure MFA Provider](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-security/authentication/configure-mfa-provider.md).

## Phone number source

With the Twilio default, the user table and phone field are hardcoded to `sys_user.mobile_phone`. Standard setup offers no way to change either. A custom provider can point to a different table or field, but it lacks the table-selection interface that Email OTP provides.

|Item|Detail|
|----|------|
|Why it matters|Departments whose users live outside `sys_user` \(for example CSM consumer records\) cannot use Twilio without a custom-scripted provider|
|Single provider limit|Only one provider setup can be active at a time, so multiple tables or departments cannot coexist|

## Assistant Designer

-   SMS OTP appears in the Caller Verification factor picker only when its plugin is installed and the SMS OTP record in the `sys_authentication_factor` table is set to true.
-   The picker does not check configuration completeness when you select a factor. A missing or invalid Twilio Account SID causes authentication to fail at runtime, when a caller tries to authenticate.

## Voice input

Keypad input is the default. To let callers speak the code:

1.  Go to **All** &gt; **Authentication Factors** &gt; **Services** &gt; **Service Configurations** &gt; **New**.
2.  Set **Authentication Factor** to **SMS OTP**.
3.  Leave **Service Profile Table** and **Service Profile** empty to apply to all services, or set them to target one service.
4.  Set **Input Type** to **Voice**.
5.  Review the three read-only fields that the platform fills in: **Input Format Description**, **Input Format Example**, and **Input Validation Pattern**.

## Recommended use

For medium-security services, pair KBA as the first factor with SMS OTP as the second. For callers without a smartphone, KBA with Email OTP is the suggested pairing.

