---
title: Create a voice assistant
description: Create an AI voice assistant to enable natural, conversational voice interactions between users and AI voice agents.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/conversational-interfaces/now-assist-in-virtual-agent/configure-voice-assistants.html
release: australia
product: Now Assist in Virtual Agent
classification: now-assist-in-virtual-agent
topic_type: task
last_updated: "2025-04-21"
reading_time_minutes: 20
breadcrumb: [View assistants, Configure assistants overview, ServiceNow Otto for Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Create a voice assistant

Create an AI voice assistant to enable natural, conversational voice interactions between users and AI voice agents.

## Before you begin

Role required: virtual\_agent\_admin or admin

Set up your preferred user identification and authentication methods to allow access to AI voice agents. See [Authentication factors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-security/authentication-factors.md) for more information.

## About this task

An AI voice assistant enables natural, conversational voice interactions between users and AI voice agents. It uses speech-to-text \(STT\), large language model \(LLM\), and text-to-speech \(TTS\) to interpret and respond to callers in real time. You can configure a voice assistant with a personalized voice, a welcome message, and fallback options. You can also assign AI voice agents that have specific AI instructions. The fallback options include live agent transfer and ticket creation, based on the origin of the call.

## Procedure

1.  Navigate to **All** &gt; **Conversational Interfaces** &gt; **Assistant Designer** &gt; **Assistants** and select **Create assistant**.

2.  Select the **Voice-only** option in the Create an assistant window and select **Continue**.

    \[Omitted image "ai-voice-assistant-voice-only-option.png"\] Alt text: Voice-only option selected in the Create an assistant dialog, showing voice mode as the channel type for the new assistant.

3.  Add basic details of the assistant.

    \[Omitted image "ai-voice-assistant-basic-details.png"\] Alt text: Basic details form with Name and Assistant instructions fields, and the How to write instructions guidance panel.

    1.  On the form, fill in the fields.

<table id="table_mp3_4nj_zcc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the voice assistant. Provide a name according to the business outcome that the voice assistant targets.

 For example: HR Service Desk

</td></tr><tr><td>

Assistant instructions

</td><td>

Instructions that tell the assistant how to handle specific situations and topics during a call. These instructions apply to all AI voice agents within the assistant. AI turns your instructions into rules that the assistant follows.

 For example: "You are an HR assistant for ServiceNow. Your job is to help callers with PTO balance, time-off requests, and payroll queries."

</td></tr></tbody>
</table>        Follow these guidelines for writing effective assistant instructions:

        -   Define the role:

            -   State the assistant's role and department, and the topics it should help callers with.
            -   Example: You are a \[role\] for \[company/department\]. Your job is to help callers with \[topic/task\].
        -   Set the voice pacing:

            -   Describe how the assistant should pace its spoken responses.
            -   Example: Speak in short, clear sentences. Pause between key points and avoid long strings of information.
        -   Define conditional scenarios:

            -   Describe how the assistant should respond to specific situations.
            -   Example: If a caller mentions a specific situation, for example, asks about a missing payment, describe what the assistant should do.
    2.  Select **Save and continue**.

        You’re directed to the Voice AI agents page.

4.  Select **Add from library** to add one or more AI voice agents to the voice assistant, and then select **Save and continue**.

    **Note:** Adding AI agents is optional. If no AI agents are added, you can add them later by editing this assistant. The assistant is inactive. Select **Add from library** to add an existing agent, or select **Create** to create a new one. See [Create an AI voice agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/create-a-voice-enabled-ai-agent.md) for more information.

5.  Select a language and a voice persona.

    \[Omitted image "ai-voice-assistant-language-voice-step.png"\] Alt text: Language and voice step showing the Opening message field, primary and secondary language selection, and the Welcome message, Voice persona, Pronunciation dictionary, and Key term dictionary tabs.

    1.  Select the primary language that your assistant uses to interact with callers.

        You can configure a primary language and any number of secondary languages. You can select from the following languages:

        -   English
        -   German
        -   Spanish
        -   Japanese
        -   Korean
        -   Dutch
        -   Brazilian Portuguese
        -   Italian
        -   Mandarin Simplified
        -   French
        -   Canadian French
        -   British English
        -   Mexican Spanish
        -   Thai
        -   Hindi
        -   Danish
        -   Russian
        -   Turkish
        -   Polish
        -   Swedish
        -   Norwegian
        -   Australian English
        -   Irish English
        -   Finnish
        -   Czech
        -   Slovakian
        -   Ukrainian
        -   Malay
        -   Canadian English
        See [Multilingual support for voice assistants](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/now-assist-in-virtual-agent/multi-lingual-support-for-voice-assistants.md) for more information.

    2.  Enter an **Opening message** for callers to hear when the call starts.

        The opening message plays first, before any language selection. If you configure only one language, end the opening message with an intent question, for example, "Thank you for calling. How may I help you today?" because it's the only greeting callers hear. If you configure secondary languages, keep the opening message general instead, for example, "Thank you for calling. This call may be recorded for quality purposes."

    3.  On the **Welcome message** tab, add the message that plays immediately after the caller selects a language.

        This tab only applies if you configure at least one secondary language. With a single language, no language selection occurs, and no welcome message plays. After secondary languages are configured, add a separate welcome message for each language. End each welcome message with an intent question, for example, "How may I help you today?"

    4.  In the **Language input selections** section, select how callers can choose a language during the call.

        \[Omitted image "ai-voice-assistant-language-input-selections.png"\] Alt text: Language input selections section showing the DTMF option selected with a Recommended label, and the Voice option alongside it, with the Advanced settings hyperlink in the section description.

        Select **DTMF** \(dual-tone multi-frequency\) so callers can press a keypad number to select a language. Select **Voice** so callers can speak a language name. DTMF is the recommended option. You can only enable one option.

        This section is available only when secondary languages are added. For additional settings such as defining retry and goodbye messages, select the **Advanced settings** hyperlink in this section.

    5.  On the **Voice persona** tab, select a voice persona that best suits the conversational experience that you need to deliver through the voice assistant.

        \[Omitted image "ai-voice-assistant-voice-personality.png"\] Alt text: Voice persona tab showing voice persona options with audio preview controls.

        Preview the voice samples to determine the appropriate voice and tone. All AI voice agents connected to the voice assistant share the same voice.

    6.  Select **+ Add language** to add secondary languages.

        For each secondary language, select the corresponding voice persona on the **Voice persona** tab and add a welcome message on the **Welcome message** tab. When secondary languages are configured, callers are presented with a language selection prompt at the start of the call. The order of secondary languages determines the sequence in which options are presented to the caller during language selection.

    7.  On the **Pronunciation dictionary** tab, add custom pronunciations for domain-specific or company-specific terms.

        \[Omitted image "ai-voice-assistant-pronunciation-dictionary.png"\] Alt text: Pronunciation dictionary tab showing dictionary entries with Word and Phoneme columns, and an Add phoneme button.

        Select **Add phoneme** and provide the word or phrase and its pronunciation in either phonetic spelling or phoneme format. Pronunciation entries are specific to the selected language and are applied during voice interactions.

    8.  On the **Key term dictionary** tab, select **Add key term** and add a term that the STT engine might misinterpret, to help it transcribe more accurately.

        \[Omitted image "ai-voice-assistant-key-term-dictionary.png"\] Alt text: Key term dictionary tab showing key term entries that map misheard terms to their correct term, and the Add key term button.

        Key terms improve STT accuracy for domain-specific vocabulary, such as product names or acronyms that the STT engine might otherwise mishear as a similar-sounding common word or phrase.

        Results can vary based on audio quality, caller accent, and context.

        Key term entries are specific to the selected language. You can add up to 30 key terms for each language.

        **Note:** The key term dictionary is separate from the **Pronunciation dictionary**. Key terms improve STT recognition accuracy; pronunciation entries control TTS playback.

    9.  Select **Save and continue**.

        You’re directed to the Communication channels page.

6.  Set up communication channels for the user to interact with the assistant.

    Select a **Provider application** to deploy this voice assistant to. This field is required for all communication channel types.

    Configure at least one communication channel to activate the voice assistant.

    \[Omitted image "ai-voice-assistant-telephony-provider.png"\] Alt text: Communication channels step with Telephony provider tab selected, showing SIP channel type, Genesys provider, Transfer number, Transfer method, SIP Trunk information, and x-snc-param fields.

    1.  Select the **Telephony provider** tab to connect the voice assistant to a phone network.

        Select a communication channel type from the **Communication channel** drop-down list, then select a Contact Center as a Service \(CCaaS\) provider and configure the required fields. For more information, see [Integrating voice assistant with CCaaS provider](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/integrating-voice-service-with-ccaas-providers.md).

    2.  In the **Context passing** section, select **Manage context passing** to receive the caller's language, call reason, and other details from the CCaaS provider.

        The **Context passing** section is available after you link a CCaaS provider that supports context passing. For more information, see [Context passing for ServiceNow voice assistants](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/voice-context-passing.md).

        \[Omitted image "image.ai-voice-assistant-context-passing-panel-open"\] Alt text: Communication channels page with the Context passing panel open, showing Enable context passing turned on, Language selection marked Enabled, and the Call reason and Custom variables switches.

        In the **Context passing** panel, configure the following settings:

        -   **Enable context passing**: Turns context passing on or off for this voice assistant. When you turn it on, **Language selection** is enabled. When you turn it off, the other settings in the panel are unavailable.
        -   **Language selection**: Passes the language that the caller chose in your contact center, so the voice assistant responds in that language. Enabled automatically when context passing is on. The languages configured in the voice assistant must match the languages that your CCaaS provider passes.
        -   **Call reason**: Shares why the person is calling, captured in your contact center before the call reaches the voice assistant, so the voice assistant starts with the right context. Off by default.
        -   **Custom variables**: Passes custom variables defined in your contact center to give the voice assistant more context. Off by default.
        Select **Save** to keep your changes. If you select **Cancel** or leave the page with unsaved changes, you're prompted to save or discard them.

    3.  Select the **Web Real-Time Communication \(WebRTC\)** tab to connect the voice assistant to mobile, web, and external applications.

        Select **Mobile applications** to configure ServiceNow applications such as chat launcher functions, voice launcher functions, and prominent action button overrides. You can also configure external applications. For more information, see [Integrate voice assistant with mobile app voice launcher](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/integrate-voice-assistant-with-mobile-app-voice-launcher.md).

        Select **Web applications** to configure the voice call widget on your ServiceNow Portal or Engagement Messenger. For more information, see [Enable WebRTC for Voice calls](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/customer-service-management/portal-phone-widget.md).

        **Note:** Guest callers connecting through a WebRTC web application, such as an unauthenticated portal visitor, are automatically authenticated using a cookie-based session. No additional widget configuration is required. Guest callers are still subject to the identification and authentication factors you configure in the next step, Identify and authenticate the caller. For more information about the voice call widget, see [Enable WebRTC for Voice calls](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/customer-service-management/portal-phone-widget.md).

    4.  Select **Save and continue**.

        You're directed to the Caller verification page.

7.  Identify and authenticate the caller.

    Authentication settings configured in this step apply to the telephony provider communication channel. They also apply to guest callers connecting through a WebRTC web application, such as an unauthenticated portal visitor. If you selected only the mobile communication channel, or if a caller connects through a WebRTC web application while already logged in, skip this step. In these cases, the system uses the caller's existing authentication token instead.

    \[Omitted image "ai-voice-assistant-authentication.png"\] Alt text: Caller identification and authentication method selection, showing identification method cards, first and second authentication factor cards, the step-up authentication card, and advanced options.

    Ensure the identification and authentication factors are configured at the platform level before you select them here. For more information, see [Authentication factors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-security/authentication-factors.md).

    To reload available factors from the platform-level configuration without leaving this page, select **Refresh configuration** at the top of the screen. If you have unsaved changes, a confirmation dialog appears before the refresh proceeds. Use this option when authentication factors or system properties have been updated outside Assistant Designer, because those changes are not reflected automatically.

    1.  Select the method used to identify the caller when the call begins.

        Caller identification determines who the caller is before any authentication occurs. The information provided by the caller is matched with system records to identify the caller. If you select the default phone number question, the system automatically matches the caller’s registered phone number to the incoming caller ID from the telephony provider.

        To change or remove an identification method, select **Remove** on the method card.

    2.  Select the fallback method to identify the caller.

        If the caller can't be uniquely identified through the primary method, the system automatically retries using the fallback method.

    3.  Select the **First factor** and **Second factor** authentication methods to enable caller access to AI voice agents.

        Caller authentication verifies the caller’s identity before allowing access to AI voice agents that require authentication. Select a **First factor** and, when multi-factor authentication \(MFA\) is enabled, a **Second factor**. The option selected as the **First factor** is not available in the **Second factor** drop-down list. To change or remove an authentication factor, select **Remove** on the factor card. The first and second factor can each be independently cleared.

<table id="table_auth_factors_qry"><thead><tr><th>

Factor

</th><th>

Description

</th><th>

Input method

</th></tr></thead><tbody><tr><td>

Knowledge-based authentication \(KBA\)

</td><td>

Verifies the caller using preconfigured security questions, or questions that you configure at the platform level using internal records or external sources. See [Knowledge-based authentication \(Security Questions\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-security/knowledge-based-authentication.md) for more information.

</td><td>

Voice or DTMF

</td></tr><tr><td>

Okta Verify push notification

</td><td>

Sends a push notification to the caller’s registered Okta Verify app for approval. See [Push notification - Okta Verify](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-security/push-notification-okta-verify.md) for more information.

</td><td>

Approve on device

</td></tr><tr><td>

SMS verification code

</td><td>

Sends a one-time numeric code by SMS to the caller’s registered phone number. See [SMS One-time passcode \(OTP\) authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-security/sms-otp-authentication.md) for more information.

</td><td>

Voice or DTMF

</td></tr><tr><td>

Authenticator app time-based one-time password \(TOTP\)

</td><td>

The caller provides a time-based one-time password generated by an authenticator app. See [Time-based one-time password \(TOTP\) authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-security/totp-authenticator-apps.md) for more information.

</td><td>

Voice or DTMF

</td></tr><tr><td>

Soft PIN

</td><td>

The caller provides a numeric PIN enrolled through ServiceNow. See [Soft PIN authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-security/softpin-authentication.md) for more information.

</td><td>

Voice or DTMF

</td></tr><tr><td>

Email one-time password \(OTP\)

</td><td>

Sends a one-time code to the caller’s configured email address. See [Email One-time passwords \(OTP\) authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-security/email-otp-authentication.md) for more information.

</td><td>

Voice or DTMF

</td></tr></tbody>
</table>    4.  Select the step-up authentication factor.

        This step is required if one or more AI voice agents in this assistant require step-up authentication. If none do, the step is optional and you can select the factor in advance. For more information about step-up authentication, see [Step-up authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-security/step-up-authentication.md).

        Select one factor. The same factor applies to every AI voice agent in this assistant that requires step-up authentication. Supported factors are Okta Verify push notification, SMS verification code, and Authenticator app time-based one-time password \(TOTP\). The factor selected as the **First factor** or **Second factor** can also be selected for step-up authentication. The caller receives a new challenge.

        An AI agent is set to require step-up authentication in AI Agent Studio, not on this screen. When one or more AI voice agents in this assistant require step-up authentication, the step-up authentication card shows which agents require it. For more information, see [Create an AI voice agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/create-a-voice-enabled-ai-agent.md).

        To change or remove the factor, select **Remove** on the card.

        **Note:** If an AI agent is set to require step-up authentication after this assistant is saved without a step-up factor, callers reaching that agent are directed to the fallback method configured on the Safeguards screen until a factor is selected.

    5.  Enable the **Authenticate at the start of the call** option to prompt callers for authentication or identification details before the voice assistant responds to any request.

        When enabled, every caller is prompted to complete authentication or identification at the start of the call, regardless of which AI voice agent handles the interaction. If the caller's first request reaches an AI voice agent that requires step-up authentication, the caller completes first factor and second factor authentication and then completes the step-up challenge before the agent handles the request.

    6.  In the **Advanced options** section, configure the authentication type and retry attempts.

        -   **Authentication type**: Select **Multi-factor authentication \(MFA\)** to require callers to complete both a first and second factor before the system grants access. MFA is enabled by default. Select **Single factor** to require one verification method only. To enable single factor, set the `glide.voice.authenticate.mfa_mandatory` system property to `false`. This setting applies to the first and second factor only. Step-up authentication runs regardless of the authentication type selected.
        -   **Retry**: Set the number of first factor and second factor authentication attempts callers get before the system routes them to a live agent. The default is 3 attempts. This setting doesn't apply to step-up authentication, which is one attempt.
    7.  Select **Save and continue**.

        If the configuration is incomplete or inconsistent, inline messages appear next to the relevant field.

        You’re directed to the Safeguards page.

8.  Set up safeguards to create a secure and seamless experience for users interacting with the assistant.

    \[Omitted image "ai-voice-assistant-safeguards.png"\] Alt text: Safeguards step with the Fallback behavior options for telephony and WebRTC, the Enable conversation guardrails check box selected with default instructions, and Call constraints.

    1.  Set fallback options to route the call to a live agent or create a ticket.

        When a voice agent cannot complete a user's request, the system determines the appropriate fallback behavior based on the call origin, for example, telephony provider or mobile channel.

        -   A telephony provider requires either the **Connect to a live agent** option or a record producer as the fallback option.
        -   A mobile channel requires a record producer as the fallback option.
        -   **Connect to a live agent** option. When selected, this option redirects the caller to a live agent. You must set up live agent transfer for your telephony provider separately.

            **Note:** To save the conversation context before the call is transferred, turn on **Capture details before live agent handoff** on the **Transfer deflection** tab of the Advanced settings step.

        -   **Generate a ticket with record producer** option. When selected, this option creates a ticket for further tracking.

            **Note:** If you choose to use generating a ticket with record producer as the fallback option, you must keep the fields in the record producer simple and short to optimize the user experience for both the communication channels. For example, a short description, description, and an optional field for the callback number should suffice. You can also enable the **Require authentication** option, which restricts ticket creation to authenticated employees.

    2.  If you selected **Connect to a live agent**, select **Edit live agent transfer message** to change the message that the caller hears during the transfer.

        In the **Live agent transfer message** field, enter the message, and then select **Apply**. To restore the default message, select **Reset to default**.

    3.  For telephony, select **Enable conversation guardrails** to escalate calls that include threats or signs of danger to a live agent.

        When you select this option, the default guardrail instructions appear. The default instructions tell the voice assistant to watch each caller statement for threats of violence or harm and to escalate the call to a live agent.

        To use your own instructions, select **Replace with custom instructions**, enter the instructions in **Custom instructions**, and then select **Save**. After you save, **Custom instructions applied** appears. To change them, select **Edit custom instructions**. To go back to the defaults, select **Reset to default**.

        Verify your custom instructions in the test panel before you deploy the assistant. Conversation guardrails use generative AI. Results can vary, and the voice assistant may miss a threat or escalate a call that doesn't need it. Review the results regularly.

    4.  Set the time limits for call duration and reprompting users after inactivity.

        -   Set **Max call duration** to trigger fallback behavior when the call reaches this limit. You can set up to 10 minutes.
        -   Set the duration of inactivity after which the user is reprompted for a response. If there's still no response, the call is disconnected. You can set up to 300 seconds. The default is 30 seconds.
    5.  Select **Save and continue**.

        You're directed to the Advanced settings page.

9.  Configure advanced settings for the voice assistant.

    Advanced settings let you configure supplementary features for the voice assistant.

    1.  In the **Noise cancellation** sectionon the **Caller experience** tab, select the level of background noise cancellation intensity.

        Noise cancellation reduces background noise from the caller's side so the voice agent can better hear them. Select from the following levels:

        -   **Low**: Picks up even the quietest background noises. Use in quiet environments where background sounds such as TV or music may be present.
        -   **Medium** \(default\): Picks up somewhat quiet background noises. Use in environments with moderate background noise, such as public places or areas with normal talking.
        -   **High**: Picks up only the loudest background noises. Use in very noisy environments such as construction sites or areas with loud background speech.
    2.  In the **Assistant response speed** section on the **Caller experience** tab, move the slider to set how quickly the assistant replies.

        Move the slider toward **Slower** to give callers more time to follow the assistant's spoken responses. Move it toward **Faster** to speed up the assistant's spoken responses. The slider starts at the default position.

        To return the slider to the default position, select **Reset to default**.

    3.  On the **Language and voice** tab, configure the messages played during language selection.

        |Field|Description|
        |-----|-----------|
        |Retry message|Message played before each replay of the language selection prompt, up to three times.|
        |Goodbye message|Message played after the maximum number of retry attempts is reached without a valid selection.|

    4.  On the **Interruption management** tab, select **Enable interruption handling** so the voice assistant keeps its context when a caller interrupts it.

        Without interruption handling, the assistant can lose track of what it was saying when a caller speaks over it. With interruption handling, the assistant responds to the interruption and resumes where it left off, if applicable. This setting is turned off by default.

        For example, the assistant asks, "Did you book your ticket through our website or through a third party?" The caller interrupts with "Yes." With interruption handling turned on, the assistant replies, "Got it. You booked your ticket. Did you book it through our website or through a third party?" With interruption handling turned off, the assistant replies, "Got it. You booked. Let's continue," and the context of the question is lost.

        To view this example in the interface, expand **How does interruption handling work?** on the tab.

        Results can vary based on audio quality, caller accent, and context, and the assistant's responses may be inaccurate. Test the assistant before you deploy it.

    5.  On the **Transfer deflection** tab, configure how the voice assistant handles caller requests for a live agent.

        \[Omitted image "image.ai-voice-assistant-transfer-deflection"\] Alt text: Transfer deflection tab in Advanced settings showing the Capture details and Deflect live transfer requests toggles, the Deflection limit, and the instructions for each case.

        Turn on one of the following options. They are mutually exclusive, so turning on one turns off the other. Both are off by default.

        -   **Capture details before live agent handoff**: Saves the conversation context before the transfer is made.
        -   **Deflect live transfer requests**: Keeps the voice assistant helping the caller instead of transferring right away, until the deflection limit is reached.
        If you turn on **Deflect live transfer requests**, select a **Deflection limit** of 1, 2, or 3. The limit is the number of times the voice assistant deflects a caller's request for a live agent before it transfers the call. The default is 1.

        Two sets of instructions guide the voice assistant: one for when the deflection limit is not met, and one for when it is met. Each set shows default instructions. To use your own, select **Replace with custom instructions**, enter the instructions, and then select **Save**. To change saved instructions, select **Edit custom instructions**. To go back to the defaults, select **Reset to default**.

        Verify your custom instructions in the test panel before you deploy the assistant. The instructions use generative AI, so results can vary and the voice assistant's responses may be inaccurate.

    6.  Select **Save and continue**.

        You're directed to the Review page.

10. Review your voice assistant configuration.

    You can change the configuration later.

11. Select **Save and activate** to complete the configuration steps or review a previous step by selecting **Back**.

    Activating the assistant also activates any inactive AI agents associated with it. The following conditions must be met to activate the assistant. If any of these conditions are not met, select **Save and close** to return later.

    -   At least one communication channel is selected \(telephony provider or mobile channel\).
    -   At least one AI agent is associated with the assistant.
    -   If a telephony provider is enabled, authentication is set up and fallback is configured to either connect to a live agent or create a record producer.
    -   If a mobile channel is enabled, fallback is configured to create a record producer.

## What to do next

Test the execution of your AI voice agent by manually calling in the telephony number to see if the AI voice agent functions the way you defined it. Review the transcript and logs for troubleshooting and improving the conversational experience of users. See [AI voice agent reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/voice-agent-reference.md#section_vvs_s1f_nhc) for information on the tables containing transcript and logs.

