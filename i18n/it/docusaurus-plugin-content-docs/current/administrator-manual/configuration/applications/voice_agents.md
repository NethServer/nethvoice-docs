---
title: Agenti vocali
sidebar_position: 7
---

# Agenti vocali

Gli agenti vocali rispondono alle chiamate e possono trasferire il chiamante verso le destinazioni PBX autorizzate. Puoi partire dall’agente predefinito **Receptionist** oppure creare un agente **Basic Voice**.

:::info Disponibilità
L’anteprima è facoltativa e supporta OpenAI GPT-Live tramite WebSocket. I trasporti SIP, inclusi OpenAI Realtime, Grok e CleverAI esterno, richiedono un’opzione separata per il laboratorio e nuovi test audio. L’anteprima richiede una nuova installazione di Agenti vocali. Per i database di sviluppo precedenti, vedi [Recuperare un’installazione alfa](#recover-alpha).
:::

## Prima di iniziare {#before-you-start}

1. Accedi all’amministrazione del cluster NethServer 8 e apri l’istanza NethVoice che gestisce le chiamate. In **Integrazioni**, abilita **Anteprima agenti vocali**. L’opzione è inizialmente disattivata.
2. Inserisci la chiave di progetto condivisa in **API Key OpenAI** se gli agenti devono usare la credenziale del modulo. Gli agenti possono usare questa chiave anche con entrambe le trascrizioni disattivate. Il provider può addebitare costi di utilizzo.
3. Salva e verifica lo stato di applicazione delle impostazioni di Satellite. Se ci sono chiamate o trascrizioni in corso, Satellite ne attende la conclusione prima di applicare la modifica. Durante l’attesa resta in uso la configurazione precedente. In caso di errore, consulta il registro dell’attività o del servizio del modulo, correggi la causa e riprova.
4. Apri **Agenti vocali** dal menu applicazioni del Wizard NethVoice. L’editor utilizza la sessione amministrativa esistente. Configura un percorso di prova e una destinazione PBX di fallback prima di inoltrare chiamate ordinarie.

NethVoice deve raggiungere OpenAI in HTTPS in uscita (porta TCP 443) per la verifica delle credenziali e per le chiamate GPT-Live. GPT-Live non richiede porte in ingresso né un webhook pubblico.

Con l’anteprima disattivata, le chiamate instradate verso un agente vocale seguono la sua destinazione alternativa e l’editor degli agenti non è disponibile. Prima della disattivazione, **Integrazioni** elenca le rotte che cambieranno. Disattivando l’anteprima si conservano bozze, pubblicazioni e credenziali per la successiva riattivazione. Su un clone l’anteprima è inizialmente disattivata. Prima di abilitarla verifica nome host, credenziali e instradamento del clone separatamente dall’istanza di origine.

## Configurare un trunk del provider {#configure-provider-trunk}

1. Apri **Trunk dei provider**, crea un trunk OpenAI e inserisci l’**ID progetto OpenAI** se il trunk deve supportare anche le chiamate SIP.
2. Seleziona **Chiave delle integrazioni NethVoice** per usare la credenziale del modulo, oppure **Chiave dedicata** e inserisci una chiave di progetto per il trunk. In modifica, lascia vuoto il campo della chiave dedicata per conservare quella salvata. Per eliminare la chiave dedicata, seleziona esplicitamente la chiave delle integrazioni.
3. Salva il trunk. Se è impostato un ID progetto, NethVoice verifica che la chiave possa accedere al progetto e rifiuta una chiave che non può farlo. Se il provider è irraggiungibile, il trunk viene salvato senza questa verifica. Seleziona **Verifica credenziale** per controllare la chiave in qualsiasi momento. Se la chiave viene rifiutata, correggila dove è stata impostata.
4. Nella pagina dell’agente scegli il modello di conversazione e la voce. Per l’anteprima seleziona GPT-Live. La connessione WebSocket in uscita funziona senza segreto di firma o webhook pubblico.

Prima di rimuovere la chiave condivisa in **Integrazioni**, controlla l’elenco degli agenti pubblicati che la utilizzano. Quando la modifica diventa effettiva, le nuove chiamate di questi agenti seguono il fallback nativo fino al ripristino di una chiave valida.

### Configurazione automatica del webhook SIP OpenAI in laboratorio {#automatic-openai-webhook}

Dopo aver salvato un trunk OpenAI per le chiamate SIP Realtime locali, seleziona **Configura webhook** nella sua riga. NethVoice controlla gli endpoint esistenti del progetto, crea se necessario un endpoint riconoscibile `NethVoice <ID trunk> <hostname>` e cifra il segreto di firma restituito nell'archivio delle credenziali lato server esistente. L'ID dell'endpoint e la sua associazione sono conservati privatamente; il browser riceve solo lo stato della configurazione. L'URL deriva dal nome host pubblico configurato in NethVoice e termina con `/satellite-webhooks/openai`; l'evento sottoscritto è `realtime.call.incoming`.

La configurazione riguarda **il progetto della chiave API**. Verifica che l'ID progetto inserito appartenga allo stesso progetto. NethVoice non verifica questa associazione e non richiede una chiave API Admin. La chiave di progetto deve avere i permessi per elencare e creare endpoint webhook. Verifica la raggiungibilità HTTPS pubblica prima di effettuare chiamate.

La colonna **Webhook** mostra la configurazione automatica, un segreto salvato manualmente, una configurazione modificata o un recupero richiesto. Ripetere la configurazione riutilizza un endpoint corrispondente quando il segreto associato è salvato localmente, anche per trunk che condividono progetto, chiave e ID progetto. Gli endpoint estranei o in conflitto non vengono modificati. Se cambi chiave API, ID progetto o nome host pubblico, verifica nuovamente la configurazione. La ricerca degli endpoint non verifica la consegna dei webhook o la disponibilità delle chiamate.

Se un endpoint esiste ma il segreto di firma non è disponibile, recupera il segreto conservato oppure ruotalo esplicitamente nella dashboard OpenAI, poi modifica il trunk e salva manualmente quel segreto. Dopo che l'azione ha identificato l'endpoint, **Configura webhook** può associarlo al segreto inserito manualmente. NethVoice non ruota o elimina automaticamente i segreti del provider. Il provider restituisce il segreto completo solo alla creazione o alla rotazione.

Se OpenAI non risponde in tempo, restituisce una risposta di creazione incompleta o il salvataggio locale fallisce, riprova **Configura webhook** per controllare gli endpoint esistenti. Una creazione non risolta rimane bloccata anche se non è ancora visibile nell'elenco, per evitare duplicati; verifica il progetto della chiave API e completa il recupero manuale. Per gli errori di salvataggio locale, controlla la disponibilità del database e la chiave di cifratura. Gli errori non includono credenziali o contenuti delle risposte del provider.

L'azione non è disponibile per Grok, CleverAI e trunk usati solo da GPT-Live. Un trunk OpenAI condiviso può comunque configurare il webhook per i suoi agenti SIP Realtime. GPT-Live usa WebSocket e non richiede questo webhook. La configurazione non pubblica agenti e non modifica le rotte.

### Configurazione manuale del webhook in laboratorio {#manual-webhook}

Per OpenAI Realtime SIP, crea o seleziona un endpoint nel progetto OpenAI corretto usando l'**Endpoint webhook del provider** mostrato nell'editor del trunk e sottoscrivi `realtime.call.incoming`. Conserva il segreto di firma quando OpenAI lo restituisce, inseriscilo in **Segreto di firma webhook** e salva il trunk. Il segreto inserito manualmente rimane da verificare finché l’audio di una chiamata di prova firmata e associata all’agente non viene collegato. Effettua una chiamata su una rotta di prova e ricontrolla lo stato del trunk. Gli agenti SIP richiedono un segreto di firma prima della pubblicazione.

Per Grok, continua a registrare manualmente l'endpoint Grok visualizzato e il segreto di firma; la credenziale API e il segreto sono entrambi richiesti al salvataggio. Per CleverAI, configura esternamente il webhook delle chiamate in arrivo OpenAI verso CleverAI e inserisci in NethVoice solo nome e ID progetto.

## Configurare e pubblicare un agente {#configure-publish-agent}

1. Apri **Agenti** e segui l’avviso di configurazione per completare il passaggio successivo. Apri **Receptionist** per configurare l’agente integrato oppure seleziona **Crea agente**.
2. Per un nuovo agente vocale di base, completa **Generale**, **Conversazione** e **Strumenti**. Scegli un trunk del provider, un modello vocale, una voce e la lingua. Inserisci le istruzioni per la conversazione. Il saluto iniziale è opzionale.
3. Per continuare più tardi, seleziona **Annulla**, poi **Salva bozza**. Inserisci un nome prima di salvare.
4. Seleziona **Pubblica**. Dopo la pubblicazione e la sincronizzazione si apre **Agenti**. Se la pubblicazione fallisce, correggi i campi nella bozza salvata. Se un altro amministratore ha salvato le impostazioni durante la modifica, seleziona **Salva le mie modifiche** oppure **Scarta le mie modifiche**.
5. Apri **Rotte in entrata** per indirizzare le chiamate all’agente. L’avviso di configurazione scompare quando un agente disponibile per l’instradamento è usato in una rotta salvata.

Salvare una bozza non modifica la configurazione pubblicata. Le nuove chiamate utilizzano la versione pubblicata; quelle già in corso mantengono la versione selezionata all'avvio. Pubblicare esplicitamente le modifiche successive. Receptionist non può essere eliminato.

Una nuova installazione crea Receptionist disabilitato e non pubblicato. Salvare e pubblicare una configurazione completa prima di assegnare la destinazione nativa. Bozze e pubblicazioni rimangono separate; ripetere l’installazione non sovrascrive modifiche o credenziali.

### Confrontare i modelli vocali {#compare-voice-models}

L’anteprima standard usa [OpenAI GPT-Live](https://developers.openai.com/api/docs/models/gpt-live-1). Il costo dipende dal tempo di sessione attivo e il modello usa un modello di supporto per il ragionamento e gli strumenti. In **Impostazioni avanzate** del modello, il modello di supporto predefinito è GPT-6 Luna. Scegli GPT-6 Sol per attività più complesse. I valori predefiniti sono livello di ragionamento Medio, dettaglio della risposta Basso, livello di servizio Predefinito e un massimo di 2.048 token in uscita.

La modalità sperimentale SIP aggiunge i [modelli OpenAI Realtime](https://developers.openai.com/api/docs/models/gpt-realtime-2.1), con costi basati sui token audio e di testo. OpenAI presenta [Realtime 2.1 Mini](https://developers.openai.com/api/docs/models/gpt-realtime-2.1-mini) come un modello più veloce e meno costoso. Grok seleziona il proprio modello SIP e pubblica le [tariffe per le conversazioni vocali](https://docs.x.ai/developers/pricing). Configura i modelli e la fatturazione CleverAI in CleverAI.

Confronta qualità e tempi di risposta usando lo stesso copione e la stessa rotta PBX. Verifica che l’agente riconosca nomi e numeri, gestisca le interruzioni e usi gli strumenti corretti. Confronta il consumo riportato dal provider per le chiamate completate.

## Verificare le autorizzazioni di instradamento {#review-routing-permissions}

Ogni agente ha impostazioni indipendenti per gli strumenti. Attivare uno strumento per mostrarne le impostazioni. Per **Trasferisci chiamate**, selezionare **Gestisci destinazioni** per scegliere gli interni e le code che l'agente può usare. Uno strumento disabilitato non può essere utilizzato, anche se le istruzioni lo richiedono.

Per gli agenti appena configurati, i valori predefiniti sono:

| Categoria | Valore predefinito | Controllo dell'amministratore |
| --- | --- | --- |
| Interni diretti | Disabilitati; nessun interno selezionato | In **Gestisci destinazioni**, selezionare ogni interno consentito. |
| Code | Disabilitate, nessuna coda selezionata | In **Gestisci destinazioni**, selezionare ogni coda che l’agente può cercare e usare per i trasferimenti. |
| IVR | Disabilitati | L’editor corrente non espone l’attivazione degli IVR. |
| Contatti recenti | Abilitati; finestra di sette giorni | Impostare **Periodo considerato** da 1 a 90 giorni. Per escludere degli interni, scegliere **Tutti gli interni tranne quelli selezionati** e selezionarli. |

Pubblica le autorizzazioni dell’agente. Le nuove code e i nuovi interni restano indisponibili finché non vengono selezionati e pubblicati. L’agente chiede al chiamante di confermare la destinazione prima di avviare il trasferimento. In **Monitoraggio** il trasferimento risulta riuscito dopo la conferma del passaggio al PBX. Gli IVR possono essere usati come destinazioni native di fallback.

### Consultazione prima del trasferimento {#transfer-consultation}

Se attivi la consultazione sia via **chat** sia via **telefono**, l’agente mette in attesa il chiamante e invia un invito privato al collega. Il limite complessivo della consultazione è di 60 secondi, anche quando si cambia canale.

| Stato del collega | Comportamento dell’agente |
| --- | --- |
| Online con interno libero | Attende 20 secondi dall’invio dell’invito. Se non riceve alcuna risposta e l’interno è ancora libero e online, chiude la chat e chiama il collega. |
| Occupato o con telefono che squilla | Usa solo la chat. Lo stesso vale se l’interno risulta occupato allo scadere dei 20 secondi. |
| Non disturbare (DND) | Invia l’invito in chat e non fa squillare il telefono. |
| Offline, non disponibile o con stato impostato su Segreteria | Tenta la consultazione in chat senza chiamare l’interno. |
| Senza permesso di usare la chat | Chiama direttamente il collega solo se è online e l’interno è libero. |

Qualsiasi risposta in chat interrompe il passaggio automatico al telefono, anche una richiesta di chiarimento. Se il collega accetta, l’agente lo chiama per collegarlo al chiamante. Se accetta mentre non è disponibile, deve tornare disponibile e confermare di nuovo entro il tempo residuo.

Un rifiuto esplicito conclude la consultazione. Se il collega lascia un messaggio, l’agente lo riferisce al chiamante. Se dopo 20 secondi di silenzio in chat parte la chiamata di consultazione, il telefono squilla per un massimo di 20 secondi. In caso di mancata risposta o errore telefonico, l’agente non riapre la chat.

### Richiamare un contatto recente {#return-recent-call}

La ricerca usa il numero presentato dalla chiamata in ingresso e lo storico PBX per trovare i contatti interni che hanno chiamato quel numero di recente. Sono considerate sia le chiamate in uscita risposte sia quelle senza risposta. Il destinatario deve essere tra gli interni autorizzati nella configurazione pubblicata e fuori dall’elenco delle esclusioni per i chiamanti recenti. L’opzione per la composizione diretta degli interni può rimanere disattivata.

Le istruzioni predefinite di Receptionist indicano il nome di un singolo contatto trovato e chiedono conferma. Se ci sono più contatti, l'agente li nomina e chiede quale si desidera raggiungere. Numeri sconosciuti o anonimi, interni eliminati e assenza di corrispondenze non devono essere interpretati come un contatto verificato. Un contatto trovato per una chiamata non può autorizzare il trasferimento in un'altra chiamata.

Chi si presenta con il numero di un’altra persona può sapere quali colleghi autorizzati hanno chiamato quel numero e a che ora, indicativamente, anche se nessuno ha risposto. Per tenere riservato lo storico su una rotta pubblica, apri l’agente, disattiva **Contatti recenti** in **Strumenti** e seleziona **Pubblica**. Ripeti per ogni agente raggiungibile da quella rotta.

### Chiusura facoltativa della chiamata {#optional-call-ending}

**Termina la chiamata** è inizialmente disabilitato. Abilitarlo nella pagina dell’agente, impostare **Durata massima del congedo** da 1 a 10 secondi, quindi salvare e pubblicare. Consente all’agente di terminare la propria chiamata dopo una richiesta esplicita del chiamante o una conversazione completata. Il runtime limita la riproduzione del saluto e verifica la proprietà del canale del chiamante. La terminazione riuscita appare come **Terminata dall’agente**. Un’operazione fallita o non confermata è riportata come errore; dopo aver accettato la richiesta di chiusura, non trasferisce mai il chiamante al fallback.

Se il chiamante sente un saluto di congedo ma la linea resta aperta, verifica in **Attività** se l’agente ha richiesto la chiusura. Il provider vocale può salutare senza richiedere la chiusura della chiamata. La durata massima del congedo decorre da quando NethVoice accetta la richiesta.

## Aggiungere l'agente a VisualPlan {#add-to-visualplan}

Usare l'oggetto nativo **Agente** in VisualPlan e selezionare un agente abilitato, pubblicato e sincronizzato. **Nuovo agente** apre l'editor in una nuova scheda. Collegare l'uscita **Destinazione alternativa** dell'oggetto a una destinazione nativa appropriata. Senza collegamento, la chiamata termina.

Per salvare una rotta o un IVR di FreePBX che abbia un agente come destinazione occorre un amministratore FreePBX con il permesso globale (`*`). Il permesso serve anche per modificare altre impostazioni di una rotta o di un IVR che mantiene l’agente come destinazione.

Configurare il fallback in VisualPlan. Pubblicare l'agente e verificare la sincronizzazione prima di inviargli chiamate. Un errore di sincronizzazione richiede una correzione o un nuovo tentativo esplicito; una bozza salvata non rende disponibile la destinazione dell'agente.

Un interno con profilo CTI raggiunge l’agente tramite una rotta supportata di VisualPlan. Un numero creato solo in **Misc Applications** di FreePBX è fuori dal contesto di composizione di tale interno. Esegui una prova da un interno con lo stesso profilo CTI dei chiamanti previsti.

### Capacità, durata e fallback {#capacity-and-fallback}

In **Integrazioni** di NethVoice, il limite predefinito di **Chiamate GPT-Live simultanee** è due per istanza. Puoi impostarlo da 0 a 32. Con 0 tutte le nuove chiamate GPT-Live seguono il fallback. Anche la consultazione privata di un collega tramite GPT-Live occupa un posto. Quando tutti i posti sono occupati, il chiamante sente un messaggio di occupato e viene indirizzato al fallback configurato sul PBX. In **Monitoraggio** compare il motivo `capacity_exceeded`. Poco prima della durata massima l’agente richiede la riproduzione di un breve avviso nella lingua configurata. Allo scadere del tempo il fallback viene avviato anche se l’avviso non è stato riprodotto.

Ogni chiamata attiva usa CPU e memoria del nodo NethVoice per gestire l’audio. Su un nodo con una vCPU e 1,7 GB di RAM condivisi con altre applicazioni, alcune chiamate sono fallite con quattro chiamate GPT-Live simultanee e quando altri servizi occupavano la memoria. Anche due chiamate GPT-Live sono passate al fallback mentre erano in corso due chiamate SIP di laboratorio. Su un nodo con quattro vCPU e 7,5 GB di RAM condivisi con altre applicazioni, quattro chiamate GPT-Live simultanee, due chiamate GPT-Live insieme a due chiamate SIP di laboratorio e chiamate GPT-Live durante la trascrizione di una chiamata si sono concluse tutte con saluto e risposta. L’anteprima supporta GPT-Live. I trasporti SIP richiedono la modalità laboratorio. Prima di aumentare il limite, prova lo stesso numero di chiamate sul nodo di destinazione con il carico previsto. Verifica di sentire il saluto e una risposta su ciascuna e che una chiamata in eccesso raggiunga il fallback.

Se Satellite perde la connessione di controllo con Asterisk, una chiamata in corso può passare al fallback nativo o interrompersi. Dopo la riconnessione chiama di nuovo la stessa rotta e verifica che l’agente risponda.

## Consultare chiamate e prestazioni {#inspect-calls-performance}

Apri **Monitoraggio** per filtrare lo storico per periodo, agente, provider, adattatore o esito. Cerca per numero chiamante, numero chiamato, agente o ID dell’esecuzione. L’elenco e i dettagli mostrano gli orari locali, la durata, l’esito e i numeri disponibili. I totali giornalieri usano il fuso orario del browser. Un avviso in Monitoraggio indica quando viene usato UTC.

Apri **Diagnostica** per controllare lo stato del monitoraggio e la consegna degli eventi. **Prestazioni delle chiamate** e **Prestazioni degli strumenti** contengono le misure di latenza e degli strumenti. Dopo la risoluzione di un problema di consegna, **Avviso di monitoraggio precedente** resta visibile per indicare che parte dello storico può essere incompleta. La sezione **Diagnostica** dei dettagli della chiamata contiene ID dell’esecuzione, adattatore, traccia, codici di errore e consumo riportato dal provider. I percentili sono approssimativi e alcune tracce possono essere incomplete.

La conservazione dei metadati è di 90 giorni per impostazione predefinita. Gli amministratori possono modificarla tramite la variabile d'ambiente del modulo `VOICE_AGENT_MONITORING_RETENTION_DAYS` (1–3650 giorni), seguita dalla normale configurazione del modulo e da un riavvio pianificato del servizio. L'editor dell'agente non offre un controllo per questa conservazione. Ridurre la finestra elimina i dati precedenti durante la pulizia programmata; aumentarla non recupera i dati eliminati. La conservazione dello storico nativo PBX è separata.

### Trascrizione facoltativa della chiamata {#optional-call-transcription}

In **Risoluzione dei problemi**, **Trascrizione chiamata** è inizialmente disabilitata. Dopo abilitazione e pubblicazione, le chiamate OpenAI supportate possono conservare il testo cifrato del chiamante e dell'agente per gli amministratori. Selezionare una conservazione da 1 a 24 ore. La trascrizione in ingresso può aggiungere costi del provider. Questa impostazione non abilita la registrazione audio generale ed è separata dalla trascrizione esistente di Satellite.

### Dati gestiti dagli agenti vocali {#data-handling}

- Durante la chiamata, l’audio del chiamante e la conversazione vengono inviati a OpenAI per l’elaborazione.
- **Monitoraggio** conserva i metadati delle chiamate, compresi i numeri chiamante e chiamato, ricercabili dagli amministratori, per il periodo di conservazione indicato sopra.
- I contatti recenti vengono cercati nello storico chiamate del PBX in base al numero del chiamante.
- La trascrizione facoltativa conserva testo cifrato per un periodo da 1 a 24 ore.
- Gli agenti vocali non registrano l’audio delle chiamate.

## Risoluzione dei problemi e verifica {#troubleshooting-verification}

- Se l'agente non è disponibile in VisualPlan, verificare pubblicazione e sincronizzazione nativa.
- Se una destinazione richiesta non è disponibile, verificare lo strumento, le categorie e l'inventario PBX corrente. Il permesso per l'interno diretto è distinto dall'idoneità per le richiamate recenti.
- Se la chiamata termina o segue il fallback durante la connessione, consultare provider, fase e categoria di errore dell'esecuzione, quindi verificare credenziali e raggiungibilità del webhook.
- Se il monitoraggio è incompleto o non aggiornato, verificare lo stato della consegna dei dati prima di interpretare latenze e utilizzo.

Una connessione al provider o un evento di collegamento multimediale non dimostrano che il chiamante abbia sentito la voce. Durante una chiamata di prova autorizzata, verificare l'audio in entrambe le direzioni e la destinazione effettiva del trasferimento. GPT-Live utilizza un WebSocket primario del provider e un WebSocket multimediale privato di Asterisk. Per i test multimediali SIP è necessaria l’opzione di laboratorio. Non esistono un selettore del trasporto o un fallback SIP automatico. Le misure di protocollo e audio sono distinte dall’ascolto umano; qualità della conversazione, chiamate lunghe e comportamento sotto carico di trascrizione richiedono ancora verifiche dal vivo.

## Recuperare un’installazione alfa {#recover-alpha}

1. Lascia disattivata l’anteprima se l’installazione segnala un database di sviluppo non supportato, incluso alpha-v8. Conserva l’istanza originale. Evita di eliminare le tabelle degli agenti o ripetere l’installazione sui dati alfa.
2. Esegui un backup NS8 protetto dell’intera applicazione NethVoice. Conserva le versioni o i digest delle immagini del modulo, di FreePBX e di Satellite che hanno scritto i dati. Verifica che il backup includa i dati MariaDB, il file dei segreti del modulo con la chiave originale `SATELLITE_AGENT_CONFIG_KEY` e il volume eventi degli agenti vocali. La chiave originale serve per decifrare le credenziali dedicate dei trunk.
3. Per recuperare l’alfa, ripristina il backup in un’istanza isolata con le immagini alfa corrispondenti. Mantienila separata dalle rotte di produzione e dai webhook del provider durante la verifica di bozze, pubblicazioni e credenziali. Conserva il backup originale fino al completamento della prova di ripristino.
4. Per provare l’anteprima, installa le immagini compatibili su un’istanza con una nuova installazione di Agenti vocali e configura lì la funzionalità. Un normale aggiornamento NethVoice può mantenere disattivata l’anteprima e continuare a gestire chiamate PBX, chat e trascrizioni.
