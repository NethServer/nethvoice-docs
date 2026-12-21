---
title: PBX Report
sidebar_position: 4
---

# PBX Report

Con **PBX Report** puoi verificare come sono arrivate le chiamate al centralino, come le hanno gestite le code e quanto sono costate le chiamate in uscita. In NethVoice CTI apri **Applicazioni** e seleziona **PBX Report**. Il menu in alto nella barra laterale sinistra elenca i report a cui hai accesso.

## Scegliere il report {#choose}

| Che cosa vuoi sapere? | Da dove iniziare |
| --- | --- |
| Chi ha chiamato, con quale esito e chi resta da richiamare? | [Chiamate in coda e richiamate](queue-calls.md) |
| Quante chiamate sono rimaste senza risposta e quanto hanno atteso i chiamanti? | [Performance delle code](performance.md) |
| Chi ha risposto, quando erano collegati gli agenti e quali opzioni hanno scelto i chiamanti? | [Agenti, sessioni e IVR](agents-ivr.md) |
| In quali orari si concentrano le chiamate e da dove provengono? | [Dashboard e grafici delle code](charts.md) |
| Su quale numero è arrivata una chiamata o quale gruppo ha generato un costo? | [Registro chiamate e costi](calls-costs.md) |

Usa **Report Code** per analizzare l’attività di una coda. Scegli **Report Chiamate & Costi** per consultare il registro del centralino o le tue chiamate personali. Una chiamata può arrivare al centralino, passare da un menu vocale e poi entrare in coda. Il tempo trascorso nel menu precede l’attesa in coda.

## Eseguire e ripetere una ricerca {#filters}

1. Scegli il report e apri una vista. Se i filtri sono nascosti, seleziona **Visualizza filtri**.
2. Seleziona un periodo. Dove è disponibile il raggruppamento, scegli giorno, settimana, mese o anno. Per verificare una differenza nei conteggi, inizia con un solo giorno e una sola coda o numerazione.
3. Imposta gli altri filtri e seleziona **Cerca**. Controlla i **Filtri attivi** prima di confrontare due risultati.
4. Per ripetere la ricerca, seleziona **Salva ricerca**, assegna un nome e conferma. Richiamala da **Ricerca salvata** e controlla le date quando la riutilizzi.

Su NS8 il **Report Code** si aggiorna durante la notte. Le chiamate di oggi compaiono il giorno successivo in tutte le viste, comprese **Performance**, **Dati** e **Grafici**. Per seguire le code in tempo reale apri il [Gestore Code di NethVoice CTI](../nethcti/other.md#gestore-code).

## Leggere ed esportare i risultati {#export}

Se disponibile, seleziona **Mostra dettagli** per leggere in tabella i valori del grafico. I grafici con un limite di otto categorie raggruppano le voci in eccesso sotto **Altri**. Restringi la selezione per esaminare una voce specifica.

Per fare calcoli usa **Esporta CSV**. Alcuni grafici consentono anche di scegliere **Esporta PDF** o **Esporta PNG**. Prima di condividere un file, verifica il periodo e rimuovi i dati personali superflui.

Se compare l’avviso sul numero massimo di risultati, riduci il periodo o restringi i filtri prima di calcolare i totali. L’amministratore può modificare **Impostazioni → Generali → Numero massimo di risultati** dall’icona a ingranaggio nella barra superiore.
