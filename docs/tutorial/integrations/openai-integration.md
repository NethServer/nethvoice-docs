# OpenAI

[OpenAI](https://openai.com/api)  is an artificial intelligence platform that provides APIs for speech-to-text, text-to-speech, and natural language understanding.

**NethVoice** uses **OpenAI** services to generate conversation summaries and sentiment analysis.

After creating an **OpenAI** account and obtaining an API key to access these services, the key must be configured in the Integrations section of the **NethVoice** module within the NethServer 8 interface.

See [NethVoice Module Configuration](../../administrator-manual/install/nethvoice_install#module-configuration).

From NethVoice 1.8.8, OpenAI can also power [voice agents](../../administrator-manual/configuration/applications/voice_agents.md) that answer calls and transfer them to allowed destinations. The key saved in **Integrations** can be shared by the agents, but enabling the integration alone does not create an agent or route any call.
