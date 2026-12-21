---
title: Performance delle code
sidebar_position: 2
---

# Performance delle code

In **Report Code → Performance** seleziona coda, periodo e raggruppamento. Espandi **Evase** e **Non Evase** per vedere il dettaglio dei totali. Mantieni gli stessi filtri quando confronti i risultati con **Dati → Riepilogo**.

## Verificare i totali {#totals}

Per ogni coda e periodo valgono queste relazioni.

- **Entrate** = **Evase** + **Non Evase** + **Nulle**.
- **Non Evase** = **Abbandono** + **Timeout** + **Uscita No Agenti** + **Menù Uscita** + **Piena** + **Entrata No Agenti**.
- **Non Gestite** conta i [chiamanti in base all’ultima interazione](queue-calls.md#callbacks). Tieni questo dato separato dai totali delle chiamate.

Le **Entrate** includono anche i tentativi respinti perché la coda era piena o mancavano agenti idonei. Le chiamate abbandonate sono già comprese nelle **Non Evase**. Una richiamata successiva andata a buon fine lascia invariato l’esito originale.

### Esempio su una giornata {#example}

Una coda ha ricevuto 100 chiamate. Gli agenti hanno risposto a 80. Tra le restanti, 10 sono abbandonate, 5 sono andate in timeout, 2 sono uscite tramite menu e 3 sono nulle.

| Indicatore | Calcolo | Risultato |
| --- | --- | --- |
| Chiamate perse conteggiate come **Non Evase** | 10 + 5 + 2 | 17 |
| Totale delle chiamate entrate | 80 + 17 + 3 | 100 |
| Percentuale di risposta | 80 / 100 × 100 | 80% |
| Percentuale di abbandono in **Performance** | 10 / 100 × 100 | 10% |

Se nello stesso giorno compaiono 6 voci tra le **Non Gestite**, le chiamate entrate restano 100. Per calcolare una percentuale su più giorni, somma prima i conteggi e dividi per il totale delle entrate del periodo. La media semplice delle percentuali giornaliere dà lo stesso peso alle giornate con poco traffico e a quelle più intense.

## Misurare i tempi di risposta e di conversazione {#times}

L’**Attesa** misura il tempo fino alla risposta di un agente o all’uscita dalla coda. La **Durata** misura il tempo in conversazione. Confronta minimo, media e massimo per capire quanto variano i tempi tra una chiamata e l’altra.

- **60 sec %** in **Performance** indica la percentuale di chiamate con risposta in meno di 60 secondi sul totale delle entrate.
- **Qualità del Servizio (QoS)** calcola le percentuali sulle chiamate con risposta. Se gli agenti hanno risposto a 60 delle 80 chiamate dell’esempio in meno di 60 secondi, la riga dei 60 secondi indica il 75%. Per le stesse chiamate **Performance** indica il 60%.
- **Tempo di Conversazione** mostra quante conversazioni sono durate fino alla soglia indicata e la loro percentuale sul totale.

Le soglie sono cumulative. Una chiamata con risposta dopo 4 secondi rientra sia nella riga dei 5 secondi sia in quella dei 10 secondi. Sommando le righe conteresti due volte la stessa chiamata.

## Controllare le richiamate {#recall}

Espandi **Non Evase** per verificare il totale delle richiamate riuscite, la percentuale e il tempo medio di richiamata. La percentuale di richiamata si calcola dividendo il numero di richiamate riuscite per il totale delle chiamate in coda senza risposta, comprese le chiamate nulle. **Performance** calcola la media usando solo i tempi di richiamata maggiori di zero. La tabella **Tempo di Richiamata** in **Dati → Riepilogo** include nel minimo, nella media e nel massimo anche gli zeri delle chiamate fallite senza richiamata.

Con un tempo di richiamata di 120 secondi e una chiamata fallita senza richiamata, **Performance** mostra una media di 120 secondi. Il **Riepilogo** mostra un minimo di 0 secondi, una media di 60 secondi e un massimo di 120 secondi. Per un singolo numero, controlla il [Tempo di Richiamata in Per Chiamata](queue-calls.md#by-call).
