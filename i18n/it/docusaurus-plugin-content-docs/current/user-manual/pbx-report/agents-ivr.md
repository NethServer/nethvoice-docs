---
title: Agenti, sessioni e IVR
sidebar_position: 3
---

# Agenti, sessioni e IVR

Apri **Report Code → Dati** e scegli la vista adatta a ciò che vuoi contare. Un agente può ricevere più volte la stessa chiamata e un chiamante può effettuare più scelte in un menu vocale.

## Risposte e mancate risposte per agente {#agents}

Seleziona **Per Agente**, poi scegli periodo, code e agenti. Confronta risposte, tentativi senza risposta, trasferimenti e richiamate riuscite. Il report mostra anche la durata minima, media e massima delle chiamate e il tempo medio di richiamata.

**Non Risposte** conta ogni tentativo in cui il telefono di un agente ha squillato senza risposta. Se il primo agente non risponde e il secondo risponde, il primo registra una mancata risposta, il secondo una risposta e la coda una chiamata evasa. Se il telefono del primo agente squilla in due tentativi distinti senza risposta, lo stesso agente può registrare due mancate risposte per quella chiamata.

Usa [Per Chiamata](queue-calls.md#by-call) per verificare chi ha risposto. Usa **Per Agente** per capire come la coda ha distribuito le chiamate.

## Tempi e carico di lavoro {#workload}

| Campo | Come leggerlo |
| --- | --- |
| **Giorni Lavorativi** e **Login** | Giorni con attività e tempo di collegamento alla coda. Per un agente statico il login può mostrare un trattino. |
| **Pausa** e **Dopo Chiusura** | Tempo in pausa e tempo concesso dopo una chiamata con risposta prima di proporre la successiva. |
| **Effettiva** | Tempo di login meno pause e tempo dopo chiusura. |
| **Totale Chiamate** | Tempo complessivo di conversazione nelle chiamate con risposta, espresso come durata. |
| **Chiamate all’ora** | Risposte divise per le ore di login al netto delle pause. |
| **Occupazione** | Percentuale del tempo di login al netto delle pause trascorsa in conversazione. |

Per esempio, un agente resta collegato per 4 ore, con 30 minuti di pausa e 15 minuti di tempo dopo chiusura. La durata **Effettiva** è di 3 ore e 15 minuti. I due indicatori di carico usano invece 3 ore e 30 minuti. Con 28 risposte e 1 ora e 45 minuti di conversazione, la media è di 8 chiamate all’ora e l’occupazione è del 50%.

## Verificare un turno {#sessions}

Apri **Per Sessione** per verificare login, logout e pause. Filtra per agente, coda, giorno, orario e motivo. Confronta inizio, fine e durata di ogni attività con il periodo in esame. L’assenza di una durata di login per un agente statico non dimostra che l’agente fosse assente.

Per controllare il traffico in uscita, consulta le chiamate effettuate per agente in **Riepilogo** o **Per Agente**. Confronta chiamate completate, numeri distinti contattati e durate. Questi totali possono comprendere anche chiamate che non sono richiamate.

## Verificare le scelte del menu vocale {#ivr}

Apri **IVR** e seleziona il menu vocale e il periodo. Ogni riga identifica il menu, la scelta e il numero di selezioni. Filtra per scelta per esaminare un percorso specifico.

- Una cifra identifica un’opzione configurata.
- `i` indica una scelta non valida.
- `t` indica che il chiamante non ha effettuato una scelta entro il tempo previsto e ha seguito la destinazione di timeout.

Confronta la distribuzione delle scelte con il [traffico per fascia oraria](charts.md#hourly). Conta separatamente scelte e chiamanti, perché uno stesso chiamante può effettuare più selezioni.
