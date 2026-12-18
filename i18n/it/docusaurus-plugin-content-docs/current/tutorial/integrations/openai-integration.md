# OpenAI

[OpenAI](https://openai.com/api) è una piattaforma di intelligenza artificiale che fornisce API per speech-to-text, text-to-speech e comprensione del linguaggio naturale.

**NethVoice** utilizza i servizi **OpenAI** per generare riepiloghi delle conversazioni e analisi del sentiment.

Dopo aver creato un account **OpenAI** e ottenuto una chiave API per accedere a questi servizi, la chiave deve essere configurata nella sezione **Integrazioni** del modulo **NethVoice** all'interno dell'interfaccia di **NethServer 8**.

Consulta [Configurazione del modulo NethVoice](../../administrator-manual/install/nethvoice_install#module-configuration).

Da NethVoice 1.8.8, gli agenti vocali possono usare OpenAI anche per la gestione conversazionale delle chiamate. Abilita **Agenti vocali** in **Integrazioni**, poi configura il trunk del provider e i permessi di ciascun agente. Per OpenAI SIP in laboratorio serve anche un webhook. Segui le istruzioni in [Agenti vocali](../../administrator-manual/configuration/applications/voice_agents.md). La chiave nelle integrazioni del modulo può fornire una credenziale predefinita, ma abilitare soltanto questa integrazione non pubblica un agente e non crea un percorso di chiamata.

