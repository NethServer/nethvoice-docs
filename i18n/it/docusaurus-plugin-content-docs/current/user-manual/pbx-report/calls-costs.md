---
title: Registro chiamate e costi
sidebar_position: 5
---

# Registro chiamate e costi

Apri **Report Chiamate & Costi** per trovare una chiamata nel registro di dettaglio (CDR), confrontare il traffico sulle linee o verificare i costi delle chiamate in uscita.

## Trovare una chiamata {#records}

**Dati Centralino** comprende le chiamate del centralino. **Dati personali** riguarda le tue chiamate. Le sezioni disponibili dipendono dai permessi del tuo utente. Ogni vista presenta un riepilogo e una tabella con il dettaglio delle singole chiamate.

1. Scegli **Chiamate in entrata**, **Chiamate in uscita** o **Chiamate interne**. Le chiamate interne avvengono tra interni del centralino.
2. Seleziona le date e, se serve, una fascia oraria. In **Dati Centralino** puoi cercare per chiamante o chiamato. In **Dati personali** usa il chiamante per le chiamate ricevute e il chiamato per quelle effettuate. In **Dati personali → Chiamate interne** usa i filtri per data, orario, esito o durata.
3. Restringi la ricerca per esito, ad esempio risposta, mancata risposta, occupato o chiamata fallita. Per **Durata chiamata massima** scegli un valore predefinito o digita la durata totale massima in secondi.
4. Seleziona **Cerca**. Controlla data e ora, sorgente, destinazione e risultato. Le impostazioni di riservatezza possono oscurare parte del numero.

Per le chiamate in entrata il **DID** è il numero pubblico composto per raggiungere il centralino. Il **Fascio** è la connessione su cui è transitata la chiamata. Per esempio, per trovare le chiamate al numero dell’assistenza, filtra per DID e restringi la destinazione a una coda, a un gruppo di chiamata o alla segreteria. Per le chiamate in uscita usa i filtri per fascio e destinazione per esaminare una rotta specifica.

## Cercare per numero {#numbers}

Quando è disponibile il filtro **Chiamante** o **Chiamato**, puoi cercare un contatto, un utente o un gruppo CTI oppure digitare un numero. Usa `*` per indicare una sequenza qualsiasi di cifre e `|` per combinare più alternative.

- `02*` trova i numeri che iniziano per `02`.
- `*789` trova i numeri che terminano con `789`.
- `201|204` trova uno dei due interni.
- `333*|*999|*555*` trova i numeri che iniziano per `333`, terminano con `999` o contengono `555`.

## Confrontare durata e attesa {#duration}

La **Durata totale** va dall’inizio alla fine della chiamata. La **Durata effettiva** misura il tempo dopo la risposta. Per una chiamata in entrata con risposta, durata totale di 90 secondi e durata effettiva di 65 secondi, l’attesa nel CDR è di `90 − 65 = 25` secondi.

Il centralino può rispondere con un menu vocale prima che la chiamata raggiunga un agente. Per misurare il tempo di attesa nella sola coda usa le [performance delle code](performance.md#times).

## Leggere la dashboard {#dashboard}

La dashboard esclude il giorno corrente. Seleziona un periodo e confronta le linee in ingresso per fascio o per DID. Se lasci vuoto uno dei due filtri, i relativi grafici includono tutte le voci disponibili.

| Domanda | Grafici da consultare |
| --- | --- |
| Quali linee ricevono più chiamate? | Numero di chiamate in entrata, durata media e attesa media per fascio e per DID. |
| Quando si concentrano le chiamate? | Distribuzione oraria durante l’orario lavorativo e distribuzione mensile nel periodo selezionato, per fascio o DID. |
| Dove si concentra il traffico? | Ripartizione delle chiamate in entrata e in uscita per regione e provincia. |
| Quali chiamate incidono sui costi? | Chiamate in uscita per fascio e gruppo di utenti, costo per gruppo e classifica dei dieci utenti con i costi maggiori in uscita. |

Per approfondire il costo di un gruppo, confronta numero di chiamate e costo nello stesso periodo. Apri quindi **Dati Centralino → Chiamate in uscita** e controlla durata, destinazione e costo delle singole chiamate.

## Risolvere gli avvisi su destinazioni e risultati incompleti {#warnings}

- **Prefissi di destinazione non configurati.** Alcuni numeri non corrispondono a una destinazione configurata. Chiedi all’amministratore di controllare **Impostazioni → Destinazioni** e i prefissi di destinazione. Se il costo non torna, verifica anche **Costi** per il fascio e la destinazione interessati e la valuta in **Generali**.
- **Numero massimo di risultati raggiunto.** Restringi i filtri o suddividi la ricerca in periodi più brevi senza sovrapposizioni. Se l’avviso rimane, chiedi all’amministratore di verificare [il limite dei risultati](index.md#export). Anche un’esportazione limitata può omettere delle chiamate.
