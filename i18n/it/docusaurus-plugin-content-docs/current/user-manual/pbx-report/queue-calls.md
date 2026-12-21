---
title: Chiamate in coda e richiamate
sidebar_position: 1
---

# Chiamate in coda e richiamate

Per contare le chiamate perse apri **Report Code → Performance** e leggi **Non Evase**. Per sapere quali numeri potrebbero essere ancora da richiamare apri **Dati → Per Chiamate Non Gestite**. Le due viste rispondono a domande diverse.

## Seguire una chiamata in coda {#by-call}

1. Apri **Dati → Per Chiamata**. Seleziona giorno, fascia oraria e coda. Lascia vuoto il filtro agente per vedere tutti gli agenti. Se selezioni un agente, la tabella può includere anche chiamate senza risposta prive di agente assegnato.
2. Cerca il chiamante per numero o contatto. Nome e azienda provengono dalla rubrica, quando è disponibile una corrispondenza.
3. Controlla **Posizione**, attesa e risultato. Per le chiamate con risposta, **Posizione** indica il posto all’ingresso in coda. Per gli abbandoni e i timeout indica il posto all’uscita. Se un chiamante entra quinto e riaggancia quando è secondo, la tabella mostra 2. Per una chiamata con risposta puoi verificare anche chi ha risposto, gli altri agenti coinvolti e la durata della conversazione.
4. Se la chiamata non è andata a buon fine, controlla **Richiamata** e **Tempo di Richiamata**. Il report misura il tempo dall’inizio della chiamata in entrata all’inizio della prima richiamata con risposta da parte di un agente della coda verso lo stesso numero. Il report considera le richiamate con durata effettiva superiore a zero avviate nello stesso giorno di calendario della chiamata originale.

Per esempio, una chiamata inizia ed entra in coda alle 10:00. Il chiamante riaggancia alle 10:02 e un agente avvia una richiamata con risposta alle 10:05. Il **Tempo di Richiamata** è di cinque minuti.

Usa **Dati → Per Chiamante** per raggruppare le chiamate dello stesso numero per coda e periodo. Puoi confrontare il numero di chiamate, gli esiti, le richiamate riuscite, le posizioni in coda, le attese e le durate delle conversazioni. In **Dati → Riepilogo**, la voce **Chiamanti Univoci** conta ogni numero una volta per raggruppamento ed esito. Lo stesso numero può comparire in più gruppi.

## Interpretare gli esiti {#outcomes}

**Dati → Riepilogo** raggruppa le chiamate per esito. Nella tabella **Performance** trovi le seguenti voci.

| Voce | Che cosa è successo |
| --- | --- |
| **Evase** | Un agente della coda ha risposto. |
| **Abbandono** | Il chiamante ha riagganciato dopo un’attesa superiore alla soglia delle chiamate nulle. |
| **Nulle** | Il chiamante ha riagganciato dopo un’attesa inferiore o uguale alla soglia configurata. |
| **Timeout** | È scaduto il tempo massimo di attesa in coda senza che un agente rispondesse. |
| **Menù Uscita** | Il chiamante ha scelto un’opzione per uscire dalla coda. |
| **Uscita No Agenti** | Il chiamante era già in attesa quando sono venuti a mancare gli agenti idonei. |
| **Piena** | La coda aveva già raggiunto il numero massimo di chiamate in attesa e ha rifiutato l’ingresso. |
| **Entrata No Agenti** | Al momento dell’ingresso in coda mancavano agenti idonei. |

L’amministratore può verificare **Impostazioni → Generali → Durata chiamate nulle (secondi)**. La soglia si applica quando il chiamante riaggancia. Con un valore di `5` secondi, un’attesa di 5 secondi rientra tra le **Chiamate Nulle**, una di 6 secondi tra le **Chiamate Abbandonate**. La vista **Per Chiamata** può indicare **Abbandono** in entrambi i casi. Controlla l’attesa per ricostruire la suddivisione del **Riepilogo**.

## Decidere chi richiamare {#callbacks}

Durante l’aggiornamento notturno, **Per Chiamate Non Gestite** elenca i chiamanti per i quali l’ultima interazione relativa a quella coda nel periodo elaborato ha avuto esito negativo. Controlla data, numero, direzione e motivo. L’ultima interazione può essere una chiamata in entrata nella coda o qualsiasi chiamata in uscita verso lo stesso numero.

Per esempio, uno stesso numero chiama due volte la stessa coda e in entrambi i casi riaggancia dopo la soglia. La coda registra due chiamate abbandonate. Se la seconda è l’ultima interazione del periodo elaborato, il numero compare una sola volta tra le **Non Gestite**. Se una successiva chiamata in uscita verso quel numero riceve risposta ed è l’ultima interazione nello stesso periodo, il numero non compare nell’elenco. Le due chiamate abbandonate restano nel conteggio.

Se selezioni più giornate o più code, lo stesso numero può ricomparire. Prima di combinare i totali, verifica i [calcoli delle performance](performance.md#totals).
