---
title: Self-service and omnichannel engagement for CSM release notes
description: The ServiceNow Customer Service Management \(CSM\) application enables customers to connect with your organization through chat on self-service portals, consumer messaging apps, email, phone calls, and WebRTC voice widgets. See the following sections for release notes by version.The ServiceNow Customer Self-Service and Omnichannel Engagement application helps customers resolve issues through self-service portals and omnichannel interactions. This release adds an authenticated user flow and shortened source links for WhatsApp, and updates the WhatsApp service channel.The ServiceNow Customer Self-Service and Omnichannel Engagement application helps customers resolve issues through self-service portals and omnichannel interactions. This release adds a dial pad to the voice call widget and extends portal voice calls to guest users.The ServiceNow Customer Self-Service and Omnichannel Engagement application helps customers resolve issues through self-service portals and omnichannel interactions. This release adds work order visibility in the Consumer Portal and WebRTC voice calling from portal pages and the Engagement Messenger. It also includes AI Voice Agent integration with Amazon Connect for inbound call routing.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/customer-self-service-omnichannel-engagement-rn.html
release: brazil
topic_type: topic
last_updated: "2026-09-10"
reading_time_minutes: 5
keywords: [WhatsApp, account linking, authenticated user flow, shortened links, service channel, voice call widget, dial pad, DTMF, guest user, WebRTC, consumer portal, work orders, portal analytics, communities deprecation, customer self-service]
breadcrumb: [Customer Service Management release notes, Product release notes]
---

# Self-service and omnichannel engagement for CSM release notes

The ServiceNow® Customer Service Management \(CSM\) application enables customers to connect with your organization through chat on self-service portals, consumer messaging apps, email, phone calls, and WebRTC voice widgets. See the following sections for release notes by version.

## About Self-service and omnichannel engagement for CSM

-   Handle inbound calls intelligently by configuring AI Voice Agents with ServiceNow Voice and Amazon Connect.
-   Initiate WebRTC voice calls from portal pages or engagement messenger with a widget that maintains call state and context across page navigation.

See [Self-service for Customer Service Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/self-service-options-csm-customers.md), and [Omnichannel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/omnichannel.md) for more information.

**Note:** Self-service and omnichannel applications are available in the ServiceNow Store. For details, see the "Activation information" section of these release notes.

## Activation and other requirements

-   **Activation information**

    Install self-service and omnichannel applications, such as OpenFrame and Interaction Controls Component \(ICC\), by requesting them from the ServiceNow Store. Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

-   **Upgrade information**

    Introduced dynamic resizing to the Active Call Interaction Control toolbar. Buttons adapt to container width at runtime while keyboard navigation and focus order remain consistent.

-   **Browser requirements**

    The WebRTC voice call widget is not supported on mobile browsers.

-   **Additional requirements**

    Microphone permission is required for WebRTC calls on mobile devices.


**Parent Topic:**[Customer Service Management release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/customer-service-mgmt-rn-landing.md)

## Version 3.0

The ServiceNow® Customer Self-Service and Omnichannel Engagement application helps customers resolve issues through self-service portals and omnichannel interactions. This release adds an authenticated user flow and shortened source links for WhatsApp, and updates the WhatsApp service channel.

### What's new

-   **[Enable the authenticated user flow for WhatsApp](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/enable-direct-whatsapp-authenticated-flow.md)**

    Enable requesters to sign in with their ServiceNow account directly from a WhatsApp conversation by using the authenticated user flow:

    -   Receive a link to the ServiceNow login page, log in, and then confirm the account link.
    -   Enable the authenticated user flow by selecting the **Allow account linking** check box on the provider channel record. The flow is disabled by default.
    -   Control who can open the account linking page with the `account_linking_confirmation` access control. By default, only users with the **snc\_internal** role can open the page.
-   **[Shortened source links in WhatsApp synthesized responses](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/whatsapp-cloud-api-provider-properties.md)**

    View shortened source links in the Sources block of synthesized responses in the Conversational Integration with WhatsApp \(WhatsApp Cloud API\) application:

    -   Control shortened links with the new **shorten\_citation\_links** provider property. This property is `true` by default.
    -   Set the **shorten\_citation\_links** property to `false` to show the original tracked links and get link click metrics. Virtual Agent analytics doesn't record clicks on shortened links.

### What's changed

-   **[WhatsApp service channel condition and capitalization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/messg-direct-whatsapp-live-agent-conv.md)**

    Use the new default WhatsApp service channel condition, which matches only the WhatsApp subtype, and see WhatsApp capitalized correctly on related records. If you customized the WhatsApp service channel, change its condition to `Subtype is WhatsApp`.

    **Note:** Customized records aren't updated when you upgrade.


## Version 2.0

The ServiceNow® Customer Self-Service and Omnichannel Engagement application helps customers resolve issues through self-service portals and omnichannel interactions. This release adds a dial pad to the voice call widget and extends portal voice calls to guest users.

### What's new

-   **[Enable WebRTC for Voice calls](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/portal-phone-widget.md)**

    Use the voice call widget to send digits during a call and to call without signing in:

    -   Respond to automated voice prompts, such as a menu option or a PIN, using the dial pad during a connected call.
    -   Start and complete a voice call as a guest user, without signing in to the portal.
    -   Start a call as a guest user and authenticate during the call by entering a PIN using the dial pad.

## Version 1.0

The ServiceNow® Customer Self-Service and Omnichannel Engagement application helps customers resolve issues through self-service portals and omnichannel interactions. This release adds work order visibility in the Consumer Portal and WebRTC voice calling from portal pages and the Engagement Messenger. It also includes AI Voice Agent integration with Amazon Connect for inbound call routing.

### What's new

-   **[View work orders on the Consumer Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/workorders-consumerportal.md)**

    View and track work orders directly in the Consumer Portal \(B2C\) using the new Work Orders page.

-   **[Enable WebRTC for Voice calls](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/portal-phone-widget.md)**

    Customers can now make voice calls directly from portal pages or the Engagement Messenger. Call context stays intact as customers navigate between pages. These calls connect to AI Voice Agents to deliver conversational voice experiences without relying on contact center platforms.

-   **[Integrate ServiceNow Voice with Amazon Connect](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/integrate-ccc-amazonconnect.md)**

    Use ServiceNow AI Voice Agents to build conversational voice experiences by routing calls from Amazon Connect, Five9, or NICE contact center channels to deliver natural, conversational customer interactions.


### What's changed

-   **[Usage calculation of self-service experiences](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/csm-portal-user-sessions-timeouts_2.md)**

    Get more accurate portal usage data with an updated analytics definition that eliminates double-counting of guest user sessions.


### What's deprecated or removed

-   **Communities**

    Communities is no longer deployed, enhanced, or supported. The Communities plugins are set to planned deprecation status, which prevents new customer installations. Existing customers who have Communities installed can continue to use it, but new activations are no longer available. For details, see the [Deprecation Process \[KB0867184\]](https://support.servicenow.com/kb_view.do?sysparm_article=KB0867184) article in the Now Support Knowledge Base.


### Plugin information

-   **New plugins**

    WebRTC Voice \(sn-webrtc\): The WebRTC voice feature for self-service enables users to make voice calls directly from the portal interface or Engagement Messenger.

-   **Deprecated plugins**

    Communities \(com.sn\_communities\): There is no replacement for this plugin.

    Customer Communities \(com.sn\_customer\_communities\): There is no replacement for this plugin.

    Communities Contextual Search \(com.sn\_communities\_contextual\_search\): There is no replacement for this plugin.

    Communities Demo Data \(com.sn\_communities\_demo\): There is no replacement for this plugin.

    Communities Global Entities \(com.sn\_communities\_global\): There is no replacement for this plugin.

    Performance Analytics - Content Pack - Communities \(com.snc.pa.communities\): There is no replacement for this plugin.

    Gamification Core Framework \(com.snc.gamification\): There is no replacement for this plugin.

-   **Plugins planned for deprecation**

    No plugins are planned for deprecation beyond those listed above.

-   **Renamed or changed plugins**

    No plugins were renamed or changed in this release.


