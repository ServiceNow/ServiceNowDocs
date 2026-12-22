---
title: Activate the Care Team Operations Case Creation AI voice agent
description: Activate the Care Team Operations Case Creation AI voice agent to enable care team members to create and manage cases over the phone.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/healthcare-life-sciences/healthcare-operations-core/hco-now-assist-activate-voice-agent.html
release: brazil
product: Healthcare Operations Core
classification: healthcare-operations-core
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 3
breadcrumb: [Configure agentic workflows, Configure, Healthcare Operations Core, Healthcare Operations, Healthcare and Life Sciences]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Activate the Care Team Operations Case Creation AI voice agent

Activate the Care Team Operations Case Creation AI voice agent to enable care team members to create and manage cases over the phone.

## Before you begin

Role required: sn\_aia.admin

**Important:** This task activates the voice agent only. The voice agent is provided with Care Team Operations, so you don't create it, but it depends on platform voice setup that isn't covered here. Until that setup is complete, callers can't reach the agent even after you activate it. Make sure that the following are in place before you begin.

1.  Install the AI voice agents plugins. ServiceNow Otto for Voice Agents enables AI voice agents on your instance and is included with ServiceNow Otto for Platform \(sn\_genai\_platform\). To install the plugins, you need the `sn_aia_admin` role. See [Install AI voice agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/install-ai-voice-agents-plugins.md).
2.  Configure caller identification and authentication. Callers are identified, and then authenticated, before the agent gives them access. Supported authentication factors include numeric PINs, authenticator app codes, one-time passwords by SMS or email, push notifications, and knowledge-based questions. See [Authentication factor configuration for AI voice agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/configuring-authentication-factors-for-ai-voice-agents.md).
3.  Activate the voice assistant. The Care Team Operations AI Voice Assistant installs inactive. A voice assistant acts as a virtual help desk and hosts AI voice agents, so the Care Team Operations AI Voice Assistant must be active before you can add the agent to it. Review its settings, such as the welcome message, the voice profile, and the fallback options, for example transferring the caller to a live agent or creating a ticket. See [Create an AI voice assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/create-an-ai-voice-service.md).
4.  Configure a communication channel for the voice assistant. Callers connect through either a telephony provider, which is a contact center as a service \(CCaaS\) provider, or through Web Real-Time Communication \(WebRTC\) for mobile applications. The supported telephony providers are Twilio \(WebSocket\), Genesys \(WebSocket and SIP\), Amazon Connect \(PSTN\), 3CLogic \(WebSocket\), Five9 \(SIP\), NICE CXone \(SIP\), and custom SIP. Each provider has its own configuration, and some, such as Genesys, require you to copy generated values into your provider account. See [Integrating voice assistant with CCaaS provider](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/integrating-voice-service-with-ccaas-providers.md).

AI voice agents support the following large language models: Azure OpenAI, Google Gemini, and AWS Claude. Now LLM Service is also supported, in English only.

For the complete voice agent deployment process, see [Deploy AI voice agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/deploy-ai-agents-for-voice.md).

## About this task

**Important:** Beginning with the December 2026 release, this AI agent is turned OFF by default.

The voice agent is installed inactive and isn't added to the Care Team Operations AI Voice Assistant. When you activate the agent, you also add it to the voice assistant.

## Procedure

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Agentic Solutions**.

2.  Select the **AI agents** tab.

3.  Select **Care Team Operations Case Creation Voice AI Agent**.

    The node map opens.

4.  On the agent node, select **View**.

5.  Go to **Channels**.

6.  Turn on the **Otto voice assistants** toggle switch.

7.  In **Choose voice assistants**, select **Care Team Operations AI Voice Assistant**.

    The list shows the voice assistants that you created in Assistant Designer. If the assistant isn't in the list, make sure that it exists and that it's active.

8.  Select **Activate**.

9.  Select **Save**.


## Result

The Care Team Operations Case Creation AI voice agent is now activated for use with Care Team Operations.

## What to do next

Test the voice agent before you make it available to care team members. See [AI voice agent testing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/test-ai-voice-agents.md). To change the phrases that start the agent, see [Configure Care Team Operations Case Creation AI voice agent triggers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/healthcare-life-sciences/healthcare-operations-core/hco-now-assist-cto-voice-triggers.md).

