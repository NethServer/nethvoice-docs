---
title: Dashboard e grafici delle code
sidebar_position: 4
---

# Dashboard e grafici delle code

Usa **Report Code → Dashboard** per individuare un periodo di traffico intenso. Apri **Distribuzione** per leggere i valori per fascia oraria o zona, oppure **Grafici** per confrontare gli andamenti.

## Leggere la dashboard {#dashboard}

Seleziona un periodo concluso. Confronta chiamate per coda, chiamate per agente e numeri chiamanti univoci. I grafici orari mostrano arrivi, risposte, chiamate perse, chiamate effettuate dagli agenti e scelte IVR. Seleziona un agente per vedere le sue chiamate in uscita.

Per vedere quanti chiamanti sono in attesa in questo momento, apri il [Gestore Code di NethVoice CTI](../nethcti/other.md#gestore-code).

## Individuare le ore di punta {#hourly}

1. Apri **Distribuzione → Oraria** e seleziona coda e periodo.
2. Scegli fasce da 60, 30, 15 o 10 minuti. Confronta le entrate e le risposte con [gli altri esiti](queue-calls.md#outcomes) nella stessa fascia.
3. Seleziona gli agenti per vedere le loro chiamate in uscita. Seleziona un IVR per vedere come variano le scelte del menu durante la giornata.
4. Apri **Grafici → Oraria** per lo stesso periodo e verifica se i picchi di traffico coincidono con abbandoni o timeout.

Le viste orarie utilizzano l’orario lavorativo configurato. Il totale giornaliero può comprendere anche chiamate fuori dalle fasce visibili. Se il grafico si interrompe prima del previsto, controlla [l’impostazione dell’orario lavorativo](../../tutorial/faq/report-time.md).

## Confrontare carico, presenze e tempi di attesa {#graphs}

| Vista in **Grafici** | Che cosa controllare |
| --- | --- |
| **Carico** | Totale degli arrivi nel tempo. Seleziona un’origine per confrontare il traffico da una zona specifica. |
| **Per Agente** | Risposte e mancate risposte per agente e chiamate in uscita. |
| **Posizione Coda** | Media delle [posizioni registrate](queue-calls.md#by-call). Per le chiamate con risposta è la posizione all’ingresso. Per gli abbandoni e i timeout è la posizione all’uscita. |
| **Durata Media** | Media dei valori registrati come durata, compresa la posizione all’ingresso memorizzata in quel campo per abbandoni e timeout. Per la durata media delle conversazioni, consulta **Durata** in **Performance** o la tabella **Chiamate Evase** in **Dati → Riepilogo**. |
| **Attesa Media** | Tempo di attesa prima della risposta o di un esito negativo. |
| **Richiamata** | Richiamate riuscite e [tempo medio di richiamata](queue-calls.md#by-call), misurato dall’inizio della chiamata originale all’inizio della prima richiamata valida nello stesso giorno di calendario. |

Se l’attesa media aumenta a mezzogiorno, confronta gli arrivi nella stessa fascia oraria. Consulta le [sessioni degli agenti](agents-ivr.md#sessions) per verificare accessi e pause in quel periodo.

## Confrontare le zone geografiche {#area}

**Distribuzione → Geografica** raggruppa le chiamate in entrata per prefisso, comune, provincia o regione. Usa **Grafici → Per Zona** per confrontarne le proporzioni. Il report ricava la zona dalla numerazione chiamante. Il prefisso non permette di stabilire la posizione fisica della persona.

Se un grafico è vuoto, seleziona esplicitamente la coda, l’agente, l’IVR o l’origine in base al grafico. Alcuni richiedono una selezione anche quando il riepilogo mostra tutte le code. Usa **Mostra dettagli** per esaminare le categorie raggruppate sotto **Altri**.
