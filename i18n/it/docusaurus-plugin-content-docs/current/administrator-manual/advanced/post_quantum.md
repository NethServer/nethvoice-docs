---
title: Crittografia post-quantum
sidebar_position: 12
---

# Crittografia post-quantum {#post-quantum-cryptography}

Un futuro computer quantistico potrebbe rompere gli algoritmi a chiave pubblica
usati oggi, come RSA ed ECDH. Le chiamate e i dati registrati oggi potrebbero
allora essere decifrati. Gli algoritmi post-quantum resistono a questo attacco.

NethVoice li usa dove il software è pronto, e solo quando li supporta anche
l'altra parte, così i telefoni vecchi continuano a funzionare. Questa pagina
spiega dove NethVoice li usa, cosa manca e come verificare.

Per il nodo, SSH e la VPN del cluster, vedi la pagina post-quantum della
[documentazione di NethServer 8](https://docs.nethserver.org/projects/ns8/).

## Cosa conta oggi {#what-matters-now}

- Lo **scambio di chiavi** protegge il traffico. È la parte urgente: il traffico
  registrato può essere decifrato in seguito. Lo scambio di chiavi
  post-quantum è disponibile oggi. È un ibrido, `X25519MLKEM768`: resta sicuro
  finché regge uno dei suoi due algoritmi.
- L'**autenticazione** dimostra chi c'è dall'altra parte, con i certificati.
  Per falsificarla serve un computer quantistico durante la connessione, quindi
  il traffico registrato resta al sicuro. I certificati post-quantum (ML-DSA)
  non sono ancora disponibili.

## Stato in NethVoice {#status}

| Connessione | Scambio di chiavi post-quantum | Cosa fare |
|---|---|---|
| Interfacce web: amministrazione, NethVoice CTI, provisioning dei telefoni, segnalazione WebRTC su `/ws` (porta 443) | Sì | Niente |
| Telefoni, gateway e app mobile su SIP over TLS ([porta SIPS](nethvoice_proxy.md#sip-ports) del proxy, `5061` di default) | Sì, se il dispositivo lo supporta | [Aggiorna NethVoice Proxy](#update-proxy) |
| Trunk su TLS | Sì, se il provider lo supporta | [Aggiorna NethVoice Proxy](#update-proxy) |
| Audio delle chiamate dei telefoni (SRTP) | Solo se il provider del trunk lo supporta: le chiavi SRTP viaggiano dentro SIP over TLS | Usa SIP over TLS e SRTP su telefoni e trunk |
| Audio e video delle chiamate nel browser (WebRTC) | No: serve DTLS 1.3 con ML-KEM nei browser e in NethVoice | Niente per ora |
| Registrazioni via SFTP | Sì | Niente |
| Rubrica via LDAPS | Sì, se il telefono lo supporta | Niente |
| Connessioni ai servizi di intelligenza artificiale, come OpenAI e xAI | Sì, se il servizio lo supporta | Niente |
| Dominio utenti o NethVoice Proxy su un altro nodo | Tramite la VPN del cluster | Aggiungi la chiave della VPN, vedi la documentazione di NethServer 8 |

## Telefoni e SIP over TLS {#update-proxy}

Tutti i telefoni raggiungono NethVoice tramite
[NethVoice Proxy](nethvoice_proxy.md). La sua ultima release offre lo scambio
di chiavi post-quantum sulla porta SIPS e lo usa verso i trunk su TLS.
Aggiorna NethVoice Proxy dal **Software Center**: telefoni e trunk non
richiedono modifiche.

<!-- TODO: name the NethVoice Proxy release with Kamailio 6.0 (nethesis/ns8-nethvoice-proxy#268) before merging -->

Un telefono usa lo scambio di chiavi post-quantum solo se il suo firmware lo
supporta. Molti telefoni non lo supportano ancora: continuano a usare lo
scambio di chiavi classico, come prima.

Per non escludere i telefoni vecchi, il proxy accetta ancora lo scambio di
chiavi RSA classico. Non ha forward secrecy: se la chiave privata del
certificato del proxy viene rubata, il traffico registrato di quei telefoni può
essere decifrato. Tieni aggiornato il firmware dei telefoni.

## Verificare lo scambio di chiavi {#check-key-exchange}

Da un computer con OpenSSL 3.5 o successivo, verifica il proxy e l'interfaccia
web. L'output deve mostrare `X25519MLKEM768`. Se non mostra nulla, il server
non lo supporta.

```bash
openssl s_client -connect proxy.example.com:5061 -groups X25519MLKEM768 </dev/null 2>&1 | grep 'Negotiated TLS1.3 group'
openssl s_client -connect voice.example.com:443 -groups X25519MLKEM768 </dev/null 2>&1 | grep 'Negotiated TLS1.3 group'
```

Sostituisci `5061` con la porta SIPS del proxy, se l'hai cambiata.

## Certificati post-quantum {#post-quantum-certificates}

I certificati post-quantum (ML-DSA) aspettano Let's Encrypt, che li prevede per
il 2027, e i telefoni e i browser. Fino ad allora, NethServer 8 richiede i
certificati Let's Encrypt con chiavi RSA 4096. Se carichi un certificato, usa
una chiave RSA 4096 o ECDSA P-384.
