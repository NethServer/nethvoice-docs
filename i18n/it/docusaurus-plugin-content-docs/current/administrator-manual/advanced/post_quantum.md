---
title: Crittografia post-quantum
sidebar_position: 12
---

# Crittografia post-quantum {#post-quantum-cryptography}

NethVoice cifra chiamate e dati perché nessuno possa ascoltarli. La cifratura
di oggi è sicura, ma un potente **computer quantistico**, che potrebbe esistere
in futuro, potrebbe romperla. Qualcuno potrebbe registrare oggi le chiamate
cifrate e decifrarle tra qualche anno.

La **crittografia post-quantum** è un nuovo tipo di cifratura che resiste ai
computer quantistici. NethVoice la usa già in molti punti. La usa solo quando
anche l'altra parte (un telefono, un browser, un provider) la supporta, così i
dispositivi vecchi continuano a funzionare come prima.

:::tip In breve

- Tieni aggiornati NethVoice e NethVoice Proxy.
- Usa SIP cifrato (SIP over TLS) su telefoni e trunk dove puoi.
- Tieni aggiornato il firmware dei telefoni.

:::

Questa pagina riguarda solo NethVoice. Per il server, vedi la pagina
post-quantum della
[documentazione di NethServer 8](https://docs.nethserver.org/projects/ns8/).

## Cosa conta oggi {#what-matters-now}

La cifratura fa due lavori:

- **Concorda una chiave segreta** (lo *scambio di chiavi*), che poi protegge la
  chiamata o i dati. È la parte urgente, perché il traffico registrato potrebbe
  essere decifrato in seguito. La versione post-quantum è disponibile oggi: i
  tecnici la vedono come `X25519MLKEM768`. Unisce un metodo classico e uno
  post-quantum, e resta sicura finché regge almeno uno dei due.
- **Verifica chi c'è dall'altra parte**, con un *certificato*: la carta
  d'identità di un server. Per falsificarlo servirebbe un computer quantistico
  durante la chiamata, quindi il traffico registrato non è a rischio. I
  certificati post-quantum non sono ancora disponibili.

## Cosa è protetto {#status}

| Cosa | Protezione post-quantum | Cosa fare |
|---|---|---|
| Pagine web: amministrazione, NethVoice CTI, configurazione dei telefoni, telefoni nel browser (porta 443) | Sì | Niente |
| Telefoni, gateway e app mobile con SIP cifrato (SIP over TLS, [porta SIPS](nethvoice_proxy.md#sip-ports) `5061` di default) | Sì, se il dispositivo la supporta | [Aggiorna NethVoice Proxy](#update-proxy) |
| Trunk con SIP cifrato | Sì, se il provider la supporta | [Aggiorna NethVoice Proxy](#update-proxy) |
| Audio delle chiamate dei telefoni (SRTP) | Sì, se la supportano i telefoni e, per le chiamate esterne, il provider del trunk. La chiave dell'audio viaggia dentro il SIP cifrato | Usa SIP cifrato e audio cifrato su telefoni e trunk |
| Audio e video delle chiamate nel browser (WebRTC) | Non ancora: prima devono supportarla i browser e NethVoice | Niente per ora |
| Registrazioni delle chiamate scaricate via SFTP | Sì | Niente |
| Rubrica letta dai telefoni (LDAPS) | Sì, se il telefono la supporta | Niente |
| Connessioni ai servizi di intelligenza artificiale, come OpenAI e xAI | Sì, se il servizio la supporta | Niente |
| Dominio utenti o NethVoice Proxy su un altro server del cluster | Sì, se la rete del cluster (VPN) ha la sua chiave aggiuntiva | Aggiungi la chiave della VPN, vedi la documentazione di NethServer 8 |

## Telefoni e SIP cifrato {#update-proxy}

Tutti i telefoni raggiungono NethVoice tramite
[NethVoice Proxy](nethvoice_proxy.md). La sua ultima release supporta la
cifratura post-quantum per telefoni e trunk che usano SIP cifrato. Per averla,
aggiorna NethVoice Proxy dal **Software Center**. Non serve cambiare nulla su
telefoni e trunk.

<!-- TODO: name the NethVoice Proxy release with Kamailio 6.0 (nethesis/ns8-nethvoice-proxy#268) before merging -->

Un telefono usa la cifratura post-quantum solo se il suo firmware la supporta.
Molti telefoni non la supportano ancora: continuano a funzionare con la
cifratura classica, come prima.

Alcuni telefoni vecchi usano un metodo ancora più vecchio (scambio di chiavi
RSA classico). Il proxy lo accetta ancora perché questi telefoni continuino a
funzionare. È più debole: se la chiave segreta del certificato del proxy
venisse rubata, le chiamate registrate di questi telefoni potrebbero essere
decifrate. Tieni aggiornato il firmware dei telefoni.

## Verificare lo scambio di chiavi {#check-key-exchange}

Questa verifica è per i tecnici. Esegui i comandi da un computer con OpenSSL
3.5 o successivo. L'output deve mostrare `X25519MLKEM768`. Se non mostra nulla,
il server non usa la cifratura post-quantum.

**Pagine web** (porta 443): sostituisci `voice.example.com` con il nome host di
NethVoice.

```bash
openssl s_client -connect voice.example.com:443 -groups X25519MLKEM768 </dev/null 2>&1 | grep 'Negotiated TLS1.3 group'
```

**SIP cifrato** (porta 5061): sostituisci `proxy.example.com` con il nome host
di NethVoice Proxy, e `5061` con la sua porta SIPS, se l'hai cambiata.

```bash
openssl s_client -connect proxy.example.com:5061 -groups X25519MLKEM768 </dev/null 2>&1 | grep 'Negotiated TLS1.3 group'
```

## Certificati post-quantum {#post-quantum-certificates}

I certificati post-quantum non sono ancora disponibili. Let's Encrypt li
prevede per il 2027, e devono supportarli anche telefoni e browser. Fino ad
allora, NethServer 8 richiede i certificati Let's Encrypt con chiavi classiche
robuste (RSA 4096). Se carichi un tuo certificato, usa una chiave RSA 4096 o
ECDSA P-384.
