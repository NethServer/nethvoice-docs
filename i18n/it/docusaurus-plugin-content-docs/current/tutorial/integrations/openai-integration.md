# OpenAI

[OpenAI](https://openai.com/api) è una piattaforma di intelligenza artificiale che fornisce API per speech-to-text, text-to-speech e comprensione del linguaggio naturale.

**NethVoice** utilizza i servizi **OpenAI** per generare riepiloghi delle conversazioni e analisi del sentiment.

Dopo aver creato un account **OpenAI** e ottenuto una chiave API per accedere a questi servizi, la chiave deve essere configurata nella sezione **Integrazioni** del modulo **NethVoice** all'interno dell'interfaccia di **NethServer 8**.

Consulta [Configurazione del modulo NethVoice](../../administrator-manual/install/nethvoice_install#module-configuration).

Da NethVoice 1.8.8, OpenAI può essere usato anche dagli [agenti vocali](../../administrator-manual/configuration/applications/voice_agents.md), che rispondono alle chiamate e le trasferiscono verso destinazioni autorizzate. La chiave salvata in **Integrazioni** può essere condivisa dagli agenti, ma abilitare soltanto l'integrazione non crea un agente né instrada alcuna chiamata.
