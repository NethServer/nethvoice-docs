---
title: Configurazione
sidebar_position: 2
---

# Configurazione

![Nethlinklogin](/img/nethlink/nethlink_login.png)

La configurazione di NethLink è semplice e richiede solo:

1. Inserire il dominio di NethVoice CTI
2. Inserire le proprie credenziali utente
3. Inserire la password

Una volta configurato, la Phone Island di NethVoice CTI verrà automaticamente eseguita in NethLink invece che nel browser.

## Configurazione audio

![Nethlinkaudio](/img/nethlink/nethlink_audio_video.png)

Per garantire una qualità ottimale delle chiamate:

1. Selezionare il dispositivo di input (microfono) desiderato
2. Selezionare il dispositivo di output (altoparlanti/cuffie) desiderato
3. Eseguire il test audio per verificare la configurazione
4. Regolare i livelli del volume secondo necessità

## Controlli di chiamata della cuffia {#controlli-di-chiamata-della-cuffia}

Con una cuffia USB puoi gestire le chiamate dai tasti della cuffia, senza tornare allo schermo:

- rispondere a una chiamata in arrivo e chiudere quella in corso
- silenziare e riattivare il microfono
- mettere la chiamata in attesa e riprenderla, se la cuffia ha un tasto dedicato
- rifiutare una chiamata in arrivo, se la cuffia ha un tasto di occupato

La cuffia mostra inoltre lo stato della chiamata con le sue spie, ad esempio quando squilla o quando il microfono è silenziato.

NethLink trova la cuffia da solo quando la colleghi: non c'è nulla da scegliere. I controlli funzionano quando NethLink è il tuo dispositivo principale. Nelle impostazioni audio e video, la riga **Controlli di chiamata della cuffia** mostra il nome della cuffia in uso. Disattiva l'interruttore e clicca **Salva** se preferisci che i tasti della cuffia non agiscano sulle chiamate.

Con più cuffie collegate, i controlli seguono l'audio: viene usata solo la cuffia scelta come microfono o altoparlante, e le altre restano spente. Un dispositivo senza audio, come una pulsantiera o una spia di stato, viene sempre usato. Se l'audio è su un dispositivo senza controlli di chiamata, ad esempio auricolari Bluetooth o gli altoparlanti del computer, vengono usate tutte le cuffie collegate.

:::note
La cuffia deve essere collegata con un cavo USB o con il suo ricevitore USB, e deve seguire lo standard per i controlli di chiamata, come la maggior parte delle cuffie da ufficio. Una cuffia collegata direttamente in Bluetooth, senza il suo ricevitore USB, funziona per l'audio ma di solito i suoi tasti non controllano le chiamate.
:::

Se la riga mostra **Nessuna cuffia con controlli di chiamata trovata**, la cuffia è collegata solo in Bluetooth, oppure non segue lo standard: collegala con il suo cavo USB o con il suo ricevitore USB. È un limite del collegamento Bluetooth, non di NethLink: in Bluetooth i tasti sono di solito gestiti dal sistema operativo, che non li passa alle applicazioni.

## Chiamate in entrata {#configurazione-chiamate-in-entrata}

![Nethlinkaudio](/img/nethlink/nethlink_ringtone.png)

1. Scegli il suono che verrà riprodotto quando si riceve una chiamata in entrata.  
2. Seleziona quale dispositivo audio riprodurrà la suoneria.

## Configurazione delle scorciatoie da tastiera

![Nethlinkshortcut](/img/nethlink/nethlink_scorciatoia.png)

NethLink permette di personalizzare le scorciatoie da tastiera per le operazioni più comuni:

1. Aprire il menu del profilo e fare clic su **Impostazioni**
2. Selezionare **Scorciatoia per chiamare** o **Scorciatoia per la barra dei comandi**
3. Premere la combinazione di tasti desiderata
4. Salvare le impostazioni

Al momento le scorciatoie disponibili sono:

- Avvio chiamata (Command bar)
- Rispondere a una chiamata (Command bar)
- Rifiutare una chiamata (Command bar)
- Terminare una chiamata (Command bar)
- Silenziamento/attivazione audio (Command bar)
- Attesa/ripresa (Command bar)
- Ricerca rubrica (Command bar)
- Click to call (Per Chiamare)

## Impostazioni dell'applicazione

### Impostazioni generali

- Avvio automatico con il sistema operativo
- Mostra notifiche
- Abilita integrazione barra delle applicazioni
- Tema (modalità chiara/scura)

### Impostazioni notifiche

Quando il riassunto chiamata è abilitato per il tuo utente, NethLink mostra una finestra **Notifiche** nelle impostazioni. Da lì puoi abilitare o disabilitare le notifiche di sistema operativo per i riassunti chiamata pronti.

Questa preferenza viene salvata sul tuo account NethVoice ed è condivisa con il web phone CTI.

### Cambio password {#change-password}

Apri il menu del profilo, clicca **Impostazioni** → **Cambia password**, poi inserisci la password attuale e quella nuova. Le altre sessioni, compreso NethVoice CTI, vengono disconnesse, mentre NethLink resta connesso. I requisiti della password sono gli stessi di [NethVoice CTI](../nethcti/access.md#password).

- Da 7 giorni prima della scadenza, NethLink mostra una notifica di sistema una volta al giorno: cliccala per cambiare la password.
- Se la password è scaduta al login, devi sceglierne una nuova, poi accedere con quella.
- Dopo un cambio password fatto da NethVoice CTI, NethLink chiede di accedere di nuovo.

### Impostazioni della privacy

- Periodo di conservazione della cronologia delle chiamate
- Logout automatico dopo inattività
- Impostazioni di sicurezza della password

### Impostazioni avanzate

- Configurazione proxy
- Verifica del certificato SSL
- Codec audio personalizzati
- Logging di debug
