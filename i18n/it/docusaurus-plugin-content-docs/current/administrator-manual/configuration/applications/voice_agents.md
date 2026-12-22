---
title: Agenti vocali
sidebar_position: 7
---

# Agenti vocali

Gli agenti vocali rispondono alle chiamate con una voce generata dall'intelligenza artificiale, dialogano con il chiamante e trasferiscono la chiamata solo verso le destinazioni del PBX che hai autorizzato. Puoi partire dall'agente predefinito **Receptionist** oppure creare un nuovo agente **Voce base**. L'agente predefinito **Consultation assistant** può consultare un collega prima del trasferimento.

:::info Anteprima
Gli agenti vocali sono disponibili da NethVoice 1.8.8 come anteprima facoltativa. La funzionalità è disattivata per impostazione predefinita e usa il modello vocale OpenAI **GPT-Live**. L'utilizzo può comportare costi sul tuo account OpenAI.
:::

## Requisiti {#requirements}

- Un'istanza NethVoice con almeno 2 vCPU.
- Una chiave API OpenAI con accesso a GPT-Live.
- Accesso HTTPS in uscita (porta TCP 443) da NethVoice verso OpenAI. Non servono porte in ingresso né un indirizzo pubblico.
- Una destinazione di fallback nativa (ad esempio un interno, una coda o un IVR) da usare quando l'agente non è disponibile.

## Abilitare l'anteprima {#enable-preview}

1. Accedi all'amministrazione del cluster NethServer 8 e apri l'istanza NethVoice che gestisce le chiamate.
2. In **Integrazioni**, abilita **Agenti vocali** (contrassegnato come **Anteprima**).
3. Inserisci la chiave in **API Key OpenAI** se gli agenti devono usare la chiave condivisa del modulo.
4. Salva le impostazioni. Se ci sono chiamate in corso, le nuove impostazioni vengono applicate al loro termine.
5. Seleziona **Apri agenti vocali** in **Integrazioni**, oppure apri **Agenti vocali** dal menu **Applicazioni** del Wizard NethVoice. L'editor usa la sessione amministrativa già aperta.

Con l'anteprima disattivata, l'editor degli agenti non è disponibile e le chiamate instradate verso un agente seguono la sua destinazione di fallback. Prima della disattivazione, **Integrazioni** elenca le rotte che cambieranno. Agenti, bozze e credenziali vengono conservati per la successiva riattivazione.

## Configurare un trunk del provider {#configure-provider-trunk}

Il trunk del provider indica agli agenti quale chiave OpenAI usare.

1. Apri **Trunk dei provider** e crea un trunk OpenAI.
2. Scegli **Chiave delle integrazioni NethVoice** per usare la chiave salvata in **Integrazioni**, oppure **Chiave dedicata** per inserire una chiave diversa per questo trunk. In modifica, lasciando vuota la chiave dedicata si mantiene quella salvata.
3. Salva il trunk. Seleziona **Verifica credenziale** per controllare la chiave in qualsiasi momento.

Prima di rimuovere la chiave condivisa da **Integrazioni**, controlla l'elenco degli agenti pubblicati che la usano: dopo la rimozione le loro nuove chiamate seguono il fallback finché non è disponibile una chiave valida.

## Configurare e pubblicare un agente {#configure-publish-agent}

1. Apri **Agenti** e segui l'avviso di configurazione per completare il passaggio mancante. Apri **Receptionist** per configurare l'agente predefinito, oppure seleziona **Crea agente**.
2. Per un nuovo agente **Voce base**, compila **Generale**, **Conversazione** e **Strumenti**: scegli il trunk del provider, il modello vocale, la voce e la lingua, e scrivi le istruzioni per la conversazione. Il saluto iniziale è facoltativo.
3. Per continuare più tardi, seleziona **Annulla**, poi **Salva bozza**. Inserisci un nome prima di salvare.
4. Se in **Strumenti** è attivo **Trasferisci chiamate**, seleziona almeno una destinazione consentita, oppure disattiva **Trasferisci chiamate**. Per un nuovo agente, seleziona almeno una voce in **Code** o **Interni**. Per un agente esistente, usa **Gestisci destinazioni**. L'agente predefinito **Receptionist** ha **Trasferisci chiamate** attivo e nessuna destinazione selezionata, quindi non può essere pubblicato finché non completi questo passaggio.
5. Seleziona **Pubblica**. Se la verifica non va a buon fine, correggi i campi indicati nella bozza. Se un altro amministratore ha salvato l'agente mentre lo stavi modificando, scegli **Salva le mie modifiche** oppure **Scarta le mie modifiche**.
6. Instrada le chiamate verso l'agente (vedi [Instradare le chiamate verso l'agente](#route-calls)).

Salvare una bozza non modifica l'agente pubblicato. Le nuove chiamate usano la versione pubblicata, mentre quelle già in corso mantengono la versione con cui sono iniziate. L'agente **Receptionist** non può essere eliminato.

### Impostazioni del modello vocale {#voice-model}

L'anteprima usa [OpenAI GPT Live 1.1](https://developers.openai.com/api/docs/models/gpt-live-1), con costo basato sul tempo di sessione attivo. In **Impostazioni avanzate** del modello puoi modificare:

- **Modello di testo**: predefinito GPT-6 Luna. Scegli GPT-6 Sol per attività più complesse.
- **Livello di ragionamento**: predefinito Medio.
- **Dettaglio delle risposte**: predefinito Basso.
- **Livello di servizio**: predefinito Standard.
- **Lunghezza massima della risposta**: predefinita 2.048 token.

Per confrontare impostazioni diverse, usa lo stesso copione e la stessa rotta. Verifica che l'agente comprenda nomi e numeri, gestisca le interruzioni e usi gli strumenti corretti.

## Scegliere dove l'agente può trasferire le chiamate {#routing-permissions}

Ogni agente ha i propri **Strumenti**. Uno strumento disattivato non può essere usato, anche se le istruzioni lo richiedono.

**Trasferisci chiamate** è disattivato per un nuovo agente e attivo per **Receptionist**. Scegli gli interni (fino a 100) e le code verso cui l'agente può trasferire: quando crei un agente, selezionali in **Code** e **Interni**; per un agente esistente, compreso **Receptionist**, seleziona **Gestisci destinazioni**. Un agente con **Trasferisci chiamate** attivo e nessuna destinazione selezionata non può essere pubblicato.

| Destinazione | Valore predefinito | Come modificarlo |
| --- | --- | --- |
| Interni | Nessuno selezionato | Seleziona ogni interno consentito in **Gestisci destinazioni**. |
| Code | Nessuna selezionata | Seleziona ogni coda consentita in **Gestisci destinazioni**. |
| IVR | Non disponibili | Gli IVR possono essere usati solo come destinazioni di fallback. |
| Contatti recenti | Attivi, ultimi 7 giorni, solo con **Trasferisci chiamate** attivo | Imposta **Periodo considerato** da 1 a 90 giorni. Per escludere alcuni interni, scegli **Tutti gli interni tranne quelli selezionati**. |

Pubblica l'agente dopo aver modificato le destinazioni. I nuovi interni e le nuove code non sono disponibili per l'agente finché non li selezioni e pubblichi di nuovo. Quando il chiamante chiede chiaramente una destinazione precisa e consentita, l'agente trasferisce la chiamata. L'agente chiede al chiamante di scegliere o confermare quando il nome è ambiguo, oppure quando è l'agente stesso ad aver dedotto o proposto la destinazione. L'agente non può trasferire chiamate verso numeri esterni o destinazioni non selezionate.

### Consultare il collega prima del trasferimento {#transfer-consultation}

Per impostazione predefinita l'agente trasferisce direttamente il chiamante. Per chiedere prima al collega:

1. Apri l'agente predefinito **Consultation assistant** oppure crea un **Assistente di consulenza interna**. Scegli trunk del provider, modello vocale, voce e istruzioni, poi pubblicalo e abilitalo.
2. Apri l'agente. In **Trasferisci chiamate**, imposta **Trasferimento alle persone** su **Consulta prima di collegare** e seleziona l'assistente.
3. In **Consulta il collega tramite**, seleziona **Telefonata**, **Messaggio in chat** o entrambi. Pubblica l'agente.

Durante la consultazione il chiamante viene messo in attesa. La chat e la consultazione telefonica hanno ciascuna un limite di 60 secondi: se la chat non riceve risposta entro 20 secondi e l'agente chiama il collega, la consultazione telefonica parte con un nuovo limite di 60 secondi. Nessun limite può superare il tempo residuo della chiamata. Le code usano sempre il trasferimento diretto. Il collega deve essere l'interno principale di un utente con profilo CTI. La consultazione in chat richiede la chat NethVoice abilitata in **Integrazioni** e il permesso chat nel profilo CTI del collega.

Se sono selezionati sia **Messaggio in chat** sia **Telefonata**, l'agente si comporta così:

| Stato del collega | Comportamento dell'agente |
| --- | --- |
| Online e libero | Invia un invito in chat. Se non riceve risposta entro 20 secondi, chiama il collega. |
| Occupato o con telefono che squilla | Usa solo la chat. |
| Non disturbare (DND) | Invia l'invito in chat senza far squillare il telefono. |
| Offline, non disponibile o in segreteria | Tenta la chat senza far squillare il telefono. |
| Senza permesso chat | Chiama il collega solo se è online e libero. |

Se il collega accetta in chat, l'agente fa squillare il suo interno e collega il chiamante quando risponde. Un collega che accetta mentre è occupato, con il telefono che squilla o in DND deve tornare disponibile, confermare di nuovo quando richiesto prima della scadenza della consultazione e poi rispondere al telefono. Se rifiuta, l'agente informa il chiamante che il collega non è raggiungibile e riferisce l'eventuale messaggio lasciato dal collega.

### Contatti recenti {#recent-contacts}

Con **Contatti recenti** l'agente può trovare i colleghi che hanno chiamato di recente il numero del chiamante o che hanno risposto a una sua chiamata, così da rimetterli in contatto. Vengono considerati solo gli interni selezionati in **Gestisci destinazioni** e non esclusi.

### Chiudere la chiamata {#end-call}

**Termina la chiamata** è disattivato per impostazione predefinita. Se attivo, l'agente può riagganciare quando il chiamante saluta o la conversazione è conclusa. Imposta **Durata massima del congedo** da 1 a 10 secondi, poi pubblica. Le chiamate chiuse in questo modo compaiono come **Terminata dall'agente** in **Monitoraggio**.

## Instradare le chiamate verso l'agente {#route-calls}

Usa l'oggetto **Agente** in VisualPlan, oppure seleziona l'agente come destinazione di una rotta in entrata, e scegli un agente abilitato e pubblicato. **Nuovo agente** apre l'editor degli agenti in una nuova scheda.

Collega sempre l'uscita **Destinazione alternativa** dell'oggetto a una destinazione nativa. Se il fallback non è collegato, la chiamata viene chiusa.

Per salvare una rotta o un IVR che usa un agente come destinazione serve un amministratore con permessi completi (`*`).

Prima di inviare chiamate reali all'agente, prova la rotta da un interno con lo stesso profilo CTI dei chiamanti previsti.

### Chiamate simultanee e fallback {#capacity-and-fallback}

In **Integrazioni** di NethVoice, **Chiamate GPT-Live simultanee** indica quante chiamate con gli agenti possono essere attive contemporaneamente. Il valore predefinito è 2 e puoi impostarlo da 0 a 32. Con 0 tutte le nuove chiamate seguono il fallback. Una consultazione telefonica con un collega occupa un altro posto. La consultazione in chat, e la chiamata che collega il collega dopo l'accettazione in chat, invece no. Con un limite di 1, il chiamante occupa l'unico posto: la consultazione in chat funziona, ma quella telefonica non può partire.

Quando tutti i posti sono occupati, un nuovo chiamante sente un messaggio di occupato e viene indirizzato alla destinazione di fallback. Le chiamate seguono il fallback anche quando la chiave OpenAI è errata o non più valida, oppure quando viene raggiunta la durata massima della chiamata: poco prima del limite l'agente avvisa il chiamante nella lingua configurata.

Ogni chiamata usa CPU e memoria del nodo NethVoice. Prima di aumentare il limite, effettua lo stesso numero di chiamate contemporanee su quel nodo con il carico abituale e verifica che ogni chiamante senta il saluto e una risposta, e che una chiamata in più raggiunga il fallback.

## Monitoraggio {#monitoring}

Apri **Monitoraggio** per consultare lo storico delle chiamate gestite dagli agenti. Puoi filtrare per periodo, agente, provider o esito e cercare per numero chiamante, numero chiamato o agente. Per ogni chiamata sono indicati data e ora, durata ed esito. Apri una chiamata per vederne i dettagli.

I dati delle chiamate vengono conservati per 90 giorni. Lo storico chiamate del PBX è gestito separatamente.

### Trascrizione della chiamata {#call-transcription}

Nelle impostazioni **Risoluzione dei problemi** dell'agente, **Trascrizione della chiamata** è disattivata per impostazione predefinita. Se è attiva e l'agente è pubblicato, il testo della conversazione viene salvato cifrato ed è visibile agli amministratori per un periodo da 1 a 24 ore. La trascrizione può aggiungere costi OpenAI. Non registra l'audio della chiamata.

### Dati gestiti dagli agenti vocali {#data-handling}

- Durante la chiamata, l'audio del chiamante e la conversazione vengono inviati a OpenAI.
- Durante una consultazione, l'assistente può inviare a OpenAI le risposte in testo libero del collega e il contesto della chiamata, come il nome del collega e il motivo della chiamata, anche con la trascrizione disattivata.
- **Monitoraggio** conserva i dati delle chiamate, compresi i numeri chiamante e chiamato, per 90 giorni.
- I contatti recenti vengono cercati nello storico chiamate del PBX in base al numero del chiamante.
- La trascrizione facoltativa conserva testo cifrato per un periodo da 1 a 24 ore.
- Gli agenti vocali non registrano l'audio delle chiamate.

## Risoluzione dei problemi {#troubleshooting}

- **L'agente non compare in VisualPlan**: verifica che l'agente sia abilitato e pubblicato.
- **L'agente non trasferisce a un collega**: verifica che **Trasferisci chiamate** sia attivo e che l'interno sia selezionato in **Gestisci destinazioni** e pubblicato.
- **Le chiamate seguono il fallback**: verifica la chiave OpenAI con **Verifica credenziale**, la connessione in uscita verso OpenAI e il limite di **Chiamate GPT-Live simultanee**. I dettagli della chiamata in **Monitoraggio** indicano il motivo.
- **L'agente saluta ma la chiamata resta aperta**: verifica che **Termina la chiamata** sia attivo e pubblicato.
