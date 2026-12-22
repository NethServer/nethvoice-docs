---
title: Voice agents
sidebar_position: 7
---

# Voice agents

Voice agents answer calls with an AI-generated voice, talk with the caller and transfer the call only to the PBX destinations you allow. You can start from the built-in **Receptionist** agent or create a new **Basic voice** agent. The built-in **Consultation assistant** can ask a colleague before the call is transferred.

:::info Preview
Voice agents are available from NethVoice 1.8.8 as an optional preview. The feature is off by default and uses the OpenAI **GPT-Live** voice model. Using it may incur charges on your OpenAI account.
:::

## Requirements {#requirements}

- A NethVoice instance with at least 2 vCPU.
- An OpenAI API key with access to GPT-Live.
- Outbound HTTPS access (TCP port 443) from NethVoice to OpenAI. No inbound port or public address is needed.
- A native fallback destination (for example an extension, a queue or an IVR) to use when the agent is not available.

## Enable the preview {#enable-preview}

1. Sign in to the NethServer 8 cluster administration and open the NethVoice instance that handles the calls.
2. Under **Integrations**, enable **Voice agents** (marked **Preview**).
3. Enter the key in **OpenAI API Key** if the agents should use the shared module key.
4. Save the settings. If calls are in progress, the new settings are applied when they end.
5. Select **Open voice agents** in **Integrations**, or open **Voice agents** in the **Apps** menu of the NethVoice Wizard. The editor uses your existing administrator sign-in.

While the preview is disabled, the agent editor is not available and calls routed to an agent go to the agent's fallback destination. Before you disable it, **Integrations** lists the routes that will change. Agents, drafts and credentials are kept for the next time you enable the preview.

## Configure a provider trunk {#configure-provider-trunk}

A provider trunk tells the agents which OpenAI key to use.

1. Open **Provider trunks** and create an OpenAI trunk.
2. Choose **NethVoice integrations key** to use the key saved in **Integrations**, or **Dedicated key** to enter a different key for this trunk. When you edit the trunk, leaving the dedicated key blank keeps the saved one.
3. Save the trunk. Select **Test credential** to check the key at any time.

Before removing the shared key from **Integrations**, check the list of published agents that use it: after the removal their new calls go to the fallback destination until a valid key is available.

## Configure and publish an agent {#configure-publish-agent}

1. Open **Agents** and follow the setup notice to complete the next missing step. Open **Receptionist** to configure the built-in agent, or select **Create agent**.
2. For a new **Basic voice** agent, fill in **General**, **Conversation** and **Tools**: choose the provider trunk, the voice model, the voice and the language, and write the instructions for the conversation. The greeting is optional.
3. To finish later, select **Cancel**, then **Save draft**. Give the draft a name before saving.
4. If **Transfer calls** is on under **Tools**, select at least one allowed destination, or turn **Transfer calls** off. For a new agent, select at least one entry under **Queues** or **Extensions**. For an existing agent, use **Manage destinations**. The built-in **Receptionist** starts with **Transfer calls** on and no destination selected, so it cannot be published until you do this.
5. Select **Publish**. If validation fails, correct the fields shown in the draft. If another administrator saved the agent while you were editing it, choose **Save my changes** or **Discard my changes**.
6. Route the calls to the agent (see [Route calls to the agent](#route-calls)).

Saving a draft does not change the published agent. New calls use the published version, while calls already in progress keep the version they started with. The **Receptionist** agent cannot be deleted.

### Voice model settings {#voice-model}

The preview uses [OpenAI GPT Live 1.1](https://developers.openai.com/api/docs/models/gpt-live-1), billed by active session time. Under the model **Advanced settings** you can change:

- **Text model**: default GPT-6 Luna. Choose GPT-6 Sol for more complex tasks.
- **Reasoning effort**: default Medium.
- **Answer detail**: default Low.
- **Service tier**: default Standard.
- **Maximum answer length**: default 2,048 tokens.

To compare different settings, use the same call script and route. Check that the agent understands names and numbers, handles interruptions and uses the right tools.

## Choose where the agent can transfer calls {#routing-permissions}

Each agent has its own **Tools**. A tool that is turned off cannot be used, even if the instructions ask for it.

**Transfer calls** is off for a new agent and on for **Receptionist**. Choose the extensions (up to 100) and the queues the agent can transfer to: when you create an agent, select them under **Queues** and **Extensions**; for an existing agent, including **Receptionist**, select **Manage destinations**. An agent with **Transfer calls** on and no destination selected cannot be published.

| Destination | Default | How to change it |
| --- | --- | --- |
| Extensions | None selected | Select each allowed extension in **Manage destinations**. |
| Queues | None selected | Select each allowed queue in **Manage destinations**. |
| IVRs | Not available | IVRs can be used only as fallback destinations. |
| Recent contacts | On, last 7 days, only while **Transfer calls** is on | Set **Lookback period** from 1 to 90 days. To exclude some extensions, choose **All extensions except the selected ones**. |

Publish the agent after changing its destinations. New extensions and queues are not available to the agent until you select them and publish again. When the caller clearly asks for one exact, allowed destination, the agent transfers the call. The agent asks the caller to choose or confirm when the name is ambiguous, or when the agent inferred or suggested the destination itself. The agent cannot transfer calls to external numbers or to destinations that are not selected.

### Ask the colleague before transferring {#transfer-consultation}

By default the agent transfers the caller directly. To ask the colleague first:

1. Open the built-in **Consultation assistant**, or create an **Internal consultation assistant**. Choose its provider trunk, voice model, voice and instructions, then publish and enable it.
2. Open the agent. Under **Transfer calls**, set **Transfer to people** to **Consult before connecting** and select the assistant.
3. In **Consult the colleague by**, select **Phone call**, **Chat message** or both. Publish the agent.

The caller is put on hold during the consultation. The chat and the phone consultation each have a 60-second limit: when the chat gets no reply within 20 seconds and the agent calls the colleague, the phone consultation starts with a new 60-second limit. No limit can exceed the remaining call time. Queues always use direct transfer. The colleague must be the main extension of a user with a CTI profile. Chat consultation requires the NethVoice chat enabled in **Integrations** and the chat permission in the colleague's CTI profile.

When both **Chat message** and **Phone call** are selected, the agent behaves as follows:

| Colleague's status | What the agent does |
| --- | --- |
| Online and idle | Sends a chat invitation. If there is no reply within 20 seconds, it calls the colleague. |
| Busy or ringing | Uses only the chat. |
| Do not disturb (DND) | Sends the chat invitation without ringing the phone. |
| Offline, unavailable or set to voicemail | Tries the chat without ringing the phone. |
| No chat permission | Calls the colleague only if they are online and idle. |

If the colleague accepts in chat, the agent rings their extension and connects the caller when they answer. A colleague who accepts while busy, ringing or on DND must become available, confirm again when prompted before the consultation expires, and then answer the phone. If the colleague declines, the agent tells the caller that the colleague cannot be reached and relays any message left by the colleague.

### Recent contacts {#recent-contacts}

With **Recent contacts** the agent can find the colleagues who recently called the caller's number or answered a call from it, so the caller can be put back in touch with them. Only extensions selected in **Manage destinations** and not excluded can be found.

### End the call {#end-call}

**End the call** is off by default. When enabled, the agent can hang up after the caller says goodbye or the conversation is complete. Set **Maximum goodbye duration** from 1 to 10 seconds, then publish. Calls ended this way are shown as **Ended by agent** in **Monitoring**.

## Route calls to the agent {#route-calls}

Use the **Agent** object in VisualPlan, or select the agent as destination of an inbound route, and choose an enabled and published agent. **New agent** opens the agent editor in a new tab.

Always connect the **Fallback** output of the object to a native destination. If the fallback is not connected, the call is hung up.

Saving a route or an IVR that uses an agent as destination requires an administrator with full permissions (`*`).

Test the route from an extension with the same CTI profile as the expected callers before sending real calls to the agent.

### Simultaneous calls and fallback {#capacity-and-fallback}

In NethVoice **Integrations**, **Concurrent GPT-Live calls** sets how many agent calls can run at the same time. The default is 2, and you can set it from 0 to 32. With 0, all new calls go to the fallback. A phone consultation with a colleague uses another slot. A chat consultation, and the call that connects the colleague after they accept in chat, do not. With a limit of 1, the caller uses the only slot: chat consultation still works, but a phone consultation cannot start.

When all slots are in use, a new caller hears a busy message and goes to the fallback destination. Calls also go to the fallback when the OpenAI key is wrong or not valid anymore, or when the maximum call duration is reached: shortly before the limit, the agent tells the caller in the configured language.

Each call uses CPU and memory of the NethVoice node. Before raising the limit, place the same number of calls at the same time on that node under normal load, and check that every caller hears the greeting and an answer, and that an extra caller reaches the fallback.

## Monitoring {#monitoring}

Open **Monitoring** to see the history of agent calls. You can filter by period, agent, provider or outcome, and search by caller number, called number or agent. Each call shows date and time, duration and outcome. Open a call to see its details.

Call data is kept for 90 days. The PBX call history is kept separately.

### Call transcription {#call-transcription}

In the agent **Troubleshooting** settings, **Call transcription** is off by default. When it is enabled and the agent is published, the text of the conversation is saved encrypted and is visible to administrators for a period from 1 to 24 hours. Transcription may add OpenAI charges. It does not record the call audio.

### Data handled by voice agents {#data-handling}

- During a call, the caller's audio and the conversation are sent to OpenAI.
- During a consultation, the assistant may send the colleague's free-text replies and the call context, such as the colleague's name and the reason for the call, to OpenAI even when call transcription is off.
- **Monitoring** stores call data, including the caller and called numbers, for 90 days.
- Recent contacts are searched in the PBX call history using the caller number.
- The optional transcription keeps encrypted text for 1 to 24 hours.
- Voice agents do not record the call audio.

## Troubleshooting {#troubleshooting}

- **The agent is not listed in VisualPlan**: check that the agent is enabled and published.
- **The agent does not transfer to a colleague**: check that **Transfer calls** is on and that the extension is selected in **Manage destinations** and published.
- **Calls go to the fallback**: check the OpenAI key with **Test credential**, the outbound connection to OpenAI and the **Concurrent GPT-Live calls** limit. The call details in **Monitoring** show the reason.
- **The agent says goodbye but the call stays open**: check that **End the call** is enabled and published.
