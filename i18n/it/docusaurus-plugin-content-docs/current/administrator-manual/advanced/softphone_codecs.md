---
title: Codec dei softphone
sidebar_position: 12
---

# Codec dei softphone

I dispositivi softphone (client web, NethLink e app mobile) usano per impostazione predefinita l'elenco di codec `opus,g722,ulaw,alaw,h264,vp8`. Opus offre la migliore qualità audio e si comporta bene anche su reti di scarsa qualità: **per quasi tutte le installazioni l'impostazione predefinita è la scelta giusta**. Modificala solo nel caso descritto qui sotto.

## Quando modificarlo {#when-to-change-it}

Se il trunk del provider non supporta Opus (di solito offre solo G.729 o G.711), il centralino deve convertire (transcodificare) da e verso Opus ogni chiamata esterna effettuata o ricevuta da un softphone. La conversione da e verso Opus richiede circa il triplo del tempo di processore per chiamata rispetto a G.711. In una prova con un trunk G.729, una chiamata occupava circa il 6,5% di un core con Opus sul softphone, circa il 2% con G.711 e circa l'1% quando trunk e softphone usavano entrambi G.711 a-law e non serviva alcuna conversione.

La differenza conta solo sulle istanze con molte chiamate contemporanee, come i call center, o sui nodi molto carichi, dove può rendere l'audio a scatti. In questi casi puoi assegnare ai softphone dell'istanza un codec più leggero, di solito G.711 (`alaw` in Europa, `ulaw` in Nord America).

:::note
Modificare solo i codec del trunk non serve: finché i softphone usano Opus, ogni chiamata esterna viene comunque convertita.
:::

## Impostare i codec dei softphone {#set-the-softphone-codecs}

L'interfaccia utente non ha un'impostazione per questa funzione. Esegui il comando seguente sul nodo dell'istanza NethVoice (sostituisci `nethvoice1` con il nome dell'istanza):

```bash
api-cli run module/nethvoice1/set-softphone-codecs --data '{"softphone_codecs": "alaw,h264,vp8"}'
```

Scrivi i codec separati da virgole, senza spazi, in minuscolo, in ordine di preferenza:

- audio: `opus`, `g722`, `ulaw`, `alaw`;
- video: `h264`, `vp8`.

Sono i codec supportati da client web, NethLink e app mobile. L'elenco deve contenere almeno un codec audio: un elenco senza codec audio, o con qualsiasi altro nome di codec, viene rifiutato. L'elenco può essere lungo al massimo 64 caratteri.

:::warning Un solo codec audio
Inserisci nell'elenco un solo codec audio, seguito dai codec video. All'inizio di una chiamata Asterisk usa il primo codec nell'ordine della parte che avvia la chiamata, e i softphone propongono sempre Opus per primo. Con un elenco come `alaw,opus,h264,vp8`, le chiamate avviate da un softphone usano comunque Opus.
:::

Dopo il comando:

- l'elenco dei codec dei softphone esistenti viene modificato subito e la configurazione viene ricaricata senza interrompere le chiamate: quelle in corso mantengono il loro codec fino al termine e la chiamata successiva di ogni dispositivo usa il nuovo elenco;
- i softphone creati da quel momento ricevono il nuovo elenco;
- i telefoni fisici non vengono modificati;
- l'impostazione viene mantenuta da aggiornamenti del modulo, ripristini da backup e cloni dell'istanza. Non modificare a mano gli elenchi di codec dei softphone: usa sempre il comando.

## Verificare il risultato {#check-the-result}

Apri la console di Asterisk dell'istanza (sostituisci `nethvoice1` con il nome dell'istanza):

```bash
runagent -m nethvoice1 podman exec -it freepbx asterisk -r
```

- `pjsip show endpoint <interno>` mostra l'elenco dei codec di un dispositivo nel campo `allow`, ad esempio `(alaw|h264|vp8)`.
- Durante una chiamata, `pjsip show channelstats` mostra il codec di ciascuna tratta della chiamata.

## Tornare all'impostazione predefinita {#go-back-to-the-default}

Esegui il comando con un valore vuoto:

```bash
api-cli run module/nethvoice1/set-softphone-codecs --data '{"softphone_codecs": ""}'
```

I softphone tornano all'elenco predefinito con Opus per primo, a partire dalla chiamata successiva.

## A cosa si rinuncia {#what-you-give-up}

Con G.711 sui softphone:

- anche le chiamate tra due softphone sono a banda stretta, con una qualità audio inferiore a Opus;
- manca la correzione degli errori di Opus, quindi l'audio peggiora sulle reti di scarsa qualità, come le connessioni domestiche o mobili;
- ogni chiamata occupa più banda rispetto a Opus;
- le chiamate tra un softphone e un telefono fisico che preferisce G.722 vengono convertite tra G.722 e G.711.

Le videochiamate continuano a funzionare, purché i codec video restino nell'elenco.
